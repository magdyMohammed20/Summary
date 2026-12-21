(1) what is an exception filter
---------------------------------
==> a class that catches exceptions thrown while handling a request and decides the HTTP response
==> Nest already has a built-in global filter, a custom filter lets you change the response format, add logging, or map errors (like a MongoDB duplicate key) to a proper status code
==> filters run ONLY when an exception is thrown (controller, service, guard, pipe, interceptor)
==> request flow: request -> guards -> interceptors -> pipes -> controller -> service
                  an exception at any point -> exception filter -> response

(2) the built-in behavior (no filter written)
-----------------------------------------------
==> throw new NotFoundException("User not found") returns:
    { "message": "User not found", "error": "Not Found", "statusCode": 404 }
==> any error that is NOT an HttpException (a plain Error, a MongoDB error) returns:
    { "statusCode": 500, "message": "Internal server error" }
==> that is why an E11000 duplicate key from Mongo shows up as a 500 in your API

(3) built-in HTTP exceptions (@nestjs/common)
-----------------------------------------------
BadRequestException            400
UnauthorizedException          401
ForbiddenException             403
NotFoundException              404
ConflictException              409
UnprocessableEntityException   422
InternalServerErrorException   500
==> there are more (check the docs for the full list), all extend HttpException
==> custom: throw new HttpException("Custom message", HttpStatus.FORBIDDEN)
==> the argument can be a string or an object: new BadRequestException({ message: "Invalid id", field: "id" })
==> in your service: BadRequestException for an invalid id, NotFoundException when findById returns null

(4) write a custom filter (HttpException)
-------------------------------------------
    🗂️ common/filters/http-exception.filter.ts
    ------------------------------------------

    import { ArgumentsHost, Catch, ExceptionFilter, HttpException } from "@nestjs/common";
    import { Request, Response } from "express";

    @Catch(HttpException)
    export class HttpExceptionFilter implements ExceptionFilter {
      catch(exception: HttpException, host: ArgumentsHost) {
        const ctx = host.switchToHttp();
        const response = ctx.getResponse<Response>();
        const request = ctx.getRequest<Request>();
        const status = exception.getStatus();

        response.status(status).json({
          statusCode: status,
          timestamp: new Date().toISOString(),
          path: request.url,
          message: exception.message,
        });
      }
    }

==> @Catch(HttpException): the filter handles only this exception type (and its subclasses)
==> ExceptionFilter: the interface that requires the catch() method
==> ArgumentsHost: gives access to the current request and response (see 5)
==> you must send the response yourself (response.status(...).json(...))

(5) ArgumentsHost (what it is)
--------------------------------
==> host.switchToHttp()  -> getRequest(), getResponse(), getNext()
==> the same filter class can run in HTTP, WebSockets, or microservices, so Nest wraps the context
==> host.getType() returns "http" | "ws" | "rpc"
==> this lesson uses the default HTTP platform (Express)
==> with Fastify the request and response objects have different methods (use HttpAdapterHost, see 9)

(6) bind the filter: 3 levels
-------------------------------
a) one route (method)
    @Post()
    @UseFilters(HttpExceptionFilter)
    createUser(@Body() dto: CreateUserDto) { ... }

b) one controller (all its routes)
    @Controller("users")
    @UseFilters(HttpExceptionFilter)
    export class UsersController { ... }

c) the whole app (global)
    in main.ts:
    app.useGlobalFilters(new HttpExceptionFilter());

    or in app.module.ts (recommended, because it supports dependency injection):
    import { APP_FILTER } from "@nestjs/core";
    @Module({
      providers: [{ provide: APP_FILTER, useClass: HttpExceptionFilter }],
    })
    export class AppModule {}

==> prefer the class (@UseFilters(HttpExceptionFilter)) over an instance (new HttpExceptionFilter()): Nest reuses one instance and can inject dependencies
==> app.useGlobalFilters(new ...) in main.ts cannot inject dependencies
==> scope order: the filter closest to the route is tried first (method, then controller, then global)

(7) error responses with a validation message (important)
-----------------------------------------------------------
==> exception.message is not always the full text
==> ValidationPipe errors are a BadRequestException whose response body contains an ARRAY of messages
==> read the full body with exception.getResponse(): it can be a string or an object
    const res = exception.getResponse();
    const message = typeof res === "string" ? res : (res as any).message;
==> then your API returns the array of validation errors to the client (for example "username must be a string")
==> check the response shape in your Nest version before relying on it

(8) filter for MongoDB duplicate key errors (409)
---------------------------------------------------
    🗂️ common/filters/mongo-exception.filter.ts
    ---------------------------------------------

    import { ArgumentsHost, Catch, ExceptionFilter, HttpStatus } from "@nestjs/common";
    import { MongoServerError } from "mongodb";
    import { Response } from "express";

    @Catch(MongoServerError)
    export class MongoExceptionFilter implements ExceptionFilter {
      catch(exception: MongoServerError, host: ArgumentsHost) {
        const response = host.switchToHttp().getResponse<Response>();

        if (exception.code === 11000) {
          const fields = Object.keys(exception.keyPattern ?? {}).join(", ");
          return response.status(HttpStatus.CONFLICT).json({
            statusCode: HttpStatus.CONFLICT,
            message: `Duplicate value for: ${fields || "unique field"}`,
          });
        }

        return response.status(HttpStatus.INTERNAL_SERVER_ERROR).json({
          statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
          message: "Database error",
        });
      }
    }

==> 11000 is the duplicate key code (your unique username index from the schema)
==> a duplicate username now returns 409 Conflict and not a 500
==> MongoServerError comes from the "mongodb" package that Mongoose installs: if your package manager can't resolve it, install mongodb directly or check exception.code on any object instead of using the class in @Catch()
==> the field names on the error (keyPattern, keyValue) depend on the driver version: check the types you have
==> do not return the raw Mongo message to the client: it can reveal collection and index names

(9) catch everything (catch-all) + logging
--------------------------------------------
    🗂️ common/filters/all-exceptions.filter.ts
    --------------------------------------------

    import { ArgumentsHost, Catch, ExceptionFilter, HttpException, HttpStatus, Logger } from "@nestjs/common";
    import { HttpAdapterHost } from "@nestjs/core";

    @Catch()
    export class AllExceptionsFilter implements ExceptionFilter {
      private readonly logger = new Logger(AllExceptionsFilter.name);

      constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

      catch(exception: unknown, host: ArgumentsHost) {
        const { httpAdapter } = this.httpAdapterHost;
        const ctx = host.switchToHttp();

        const status = exception instanceof HttpException
          ? exception.getStatus()
          : HttpStatus.INTERNAL_SERVER_ERROR;

        const message = exception instanceof HttpException
          ? exception.message
          : "Internal server error";

        if (status >= 500) {
          this.logger.error(
            `${httpAdapter.getRequestMethod(ctx.getRequest())} ${httpAdapter.getRequestUrl(ctx.getRequest())}`,
            exception instanceof Error ? exception.stack : String(exception),
          );
        }

        httpAdapter.reply(ctx.getResponse(), {
          statusCode: status,
          timestamp: new Date().toISOString(),
          path: httpAdapter.getRequestUrl(ctx.getRequest()),
          message,
        }, status);
      }
    }

==> @Catch() with no argument catches EVERY exception (HttpException or not)
==> HttpAdapterHost works with both Express and Fastify (it wraps the platform)
==> HttpAdapterHost must be injected, so register the filter with APP_FILTER, or in main.ts:
    const httpAdapterHost = app.get(HttpAdapterHost);
    app.useGlobalFilters(new AllExceptionsFilter(httpAdapterHost));
==> log 5xx errors with the stack (for you), but send a generic message to the client (never the stack)
==> check how the logger prints in your version

(10) several filters together
-------------------------------
    providers: [
      { provide: APP_FILTER, useClass: AllExceptionsFilter },   // catch-all first
      { provide: APP_FILTER, useClass: MongoExceptionFilter },  // specific type second
    ]

==> when a catch-all filter is combined with a type-specific filter, declare the catch-all FIRST so the specific one can handle its own type (this is the guidance in the docs: confirm it for your version)
==> test the result by triggering both cases (see 13)
==> a specific filter for each error family keeps each file small (HTTP, Mongo, Mongoose)

(11) Mongoose errors (CastError and ValidationError)
------------------------------------------------------
    import { Error as MongooseError } from "mongoose";

    @Catch(MongooseError.CastError)
    export class CastErrorFilter implements ExceptionFilter {
      catch(exception: MongooseError.CastError, host: ArgumentsHost) {
        host.switchToHttp().getResponse<Response>().status(400).json({
          statusCode: 400,
          message: `Invalid value for ${exception.path}`,
        });
      }
    }

==> CastError: a value cannot be converted to the schema type (for example an invalid ObjectId in findById)
==> ValidationError: the Mongoose schema validation failed (required, minlength, ...): map it to 400 or 422
    @Catch(MongooseError.ValidationError)
==> you already validate ids in the service with isValidObjectId, a CastError filter is the global safety net for all the other places
==> keep DTO validation (class-validator) as the first defense, the schema validation as the second

(12) a custom exception class (optional)
------------------------------------------
    export class UserNotFoundException extends NotFoundException {
      constructor(id: string) {
        super(`User ${id} not found`);
      }
    }
    // in the service
    throw new UserNotFoundException(id);

==> the filter handles it automatically, because it still extends HttpException
==> a clear name makes the service code easier to read and test

(13) test it with your users API
----------------------------------
curl http://localhost:3000/users/abc                                              // 400 (invalid id)
curl http://localhost:3000/users/000000000000000000000000                         // 404 (valid id, no user)
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"username":"ali"}'    // 201
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"username":"ali"}'    // 409 duplicate (with the Mongo filter)
curl http://localhost:3000/not-a-route                                            // 404 from Nest
==> without MongoExceptionFilter the duplicate call returns 500
==> check the JSON shape of each response and the logs in the terminal
==> to test the catch-all: throw new Error("boom") inside a route temporarily, and expect 500 with a generic message

(14) exception filter vs other Nest tools
-------------------------------------------
pipe          transforms or validates INPUT (ValidationPipe, ParseIntPipe)
guard         allows or blocks the request (auth, roles)
interceptor   wraps the call: transform the RESPONSE, logging, timing, cache
filter        handles ERRORS and shapes the error response
==> a filter cannot change a successful response, an interceptor cannot (easily) replace the final error response: use the right tool

(15) common mistakes
----------------------
==> forgetting @Catch(): the filter never runs
==> not sending the response in catch() (the request hangs)
==> binding the filter but not importing it correctly, or registering it twice (double handling)
==> catching everything and hiding useful errors from the logs
==> leaking stack traces, collection names or SQL / Mongo messages to the client
==> using express types with Fastify
==> using new Filter() in main.ts and then wondering why dependency injection is undefined
==> returning a different error shape from different filters (clients cannot rely on one format)
==> relying on exception.message only and losing the validation array (see 7)
==> a global filter that catches HttpException and removes the "error" field some clients use

(16) good habits
------------------
==> one consistent error format for the whole API: { statusCode, message, path, timestamp }
==> log server errors (5xx) with the stack, return only a safe message
==> map known errors (duplicate key, cast error) to the correct 4xx status
==> keep filters in a common/filters folder, one file per filter
==> add a request id to the logs if you have several services
==> write a test for each filter with supertest (see the testing lesson in your roadmap)

(17) comparison with Express and Spring
-----------------------------------------
==> Express: a final error middleware app.use((err, req, res, next) => ...)
==> Spring Boot: @ControllerAdvice with @ExceptionHandler methods
==> NestJS exception filters play the same role as both of them