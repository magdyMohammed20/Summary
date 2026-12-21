(1) the idea
--------------
==> JWT (JSON Web Token) = a signed token the server gives after login, and the client sends on every request
==> the server does NOT keep a session: it only verifies the signature (stateless)
==> flow:
    1. POST /auth/register   create a user (password stored as a HASH)
    2. POST /auth/login      check username + password, return an access_token
    3. client sends:         Authorization: Bearer <access_token>
    4. a guard verifies the token, then the CRUD route runs
==> two different problems:
    authentication  = who are you?         (login + valid token)  -> 401 Unauthorized
    authorization   = what can you do?     (owner / role)          -> 403 Forbidden

(2) what is inside a JWT
--------------------------
==> three parts separated by dots: header.payload.signature
==> payload example: { "sub": "6b0...", "username": "ali", "role": "user", "iat": 1766300000, "exp": 1766300900 }
==> sub = the user id, iat = issued at, exp = expiry (both in seconds)
==> the payload is only ENCODED, NOT encrypted: anyone can read it (paste a token on jwt.io to see)
==> so never put a password, email, or secrets inside the payload
==> the signature proves it was not changed: changing the payload breaks the signature

(3) packages
--------------
npm i @nestjs/jwt @nestjs/config argon2
==> @nestjs/jwt: sign and verify tokens
==> @nestjs/config: read .env
==> argon2: password hashing (if it fails to install on your Mac, use bcryptjs: same idea, hash + compare)
==> never store a plain password, and never use md5 or sha1 for passwords

(4) .env (keep it out of git)
-------------------------------
JWT_SECRET=put-a-long-random-string-here
JWT_EXPIRES_IN_SECONDS=900
==> generate a secret: node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
==> 900 seconds = 15 minutes (short-lived access token)
==> add .env to .gitignore
==> in app.module.ts add: ConfigModule.forRoot({ isGlobal: true })

(5) folder structure
----------------------
src/
  auth/
    auth.module.ts
    auth.controller.ts
    auth.service.ts
    auth.guard.ts
    current-user.decorator.ts
    dto/login.dto.ts
  users/
    users.module.ts
    users.controller.ts
    users.service.ts
    dto/CreateUserDto.dto.ts
    dto/update-user.dto.ts
  schemas/User.schema.ts

(6) user schema: password and role
------------------------------------
    🗂️ schemas/User.schema.ts
    --------------------------

    import { Prop, Schema, SchemaFactory } from "@nestjs/mongoose";
    import { HydratedDocument } from "mongoose";

    export type UserDocument = HydratedDocument<User>;

    @Schema({ timestamps: true })
    export class User {
      @Prop({ required: true, unique: true, trim: true })
      username!: string;

      @Prop({ required: true, select: false })
      password!: string;

      @Prop()
      displayname?: string;

      @Prop()
      avatarUrl?: string;

      @Prop({ enum: ["user", "admin"], default: "user" })
      role!: string;
    }

    export const UserSchema = SchemaFactory.createForClass(User);

==> select: false hides the password hash from find() queries by default
==> it does NOT hide it from the document returned by save() or create(), so strip it yourself (see 9)
==> role defaults to "user", and it is NOT in any DTO, so a client cannot set it
==> required (not rquired) and username!: string, as in your earlier fixes
==> existing users in your collection have no password: they cannot log in until you add one (or delete and re-register them)

(7) DTOs
----------
    🗂️ users/dto/CreateUserDto.dto.ts  (register uses it)
    ------------------------------------------------------

    import { IsNotEmpty, IsOptional, IsString, IsUrl, MinLength } from "class-validator";

    export class CreateUserDto {
      @IsString() @IsNotEmpty() @MinLength(3)
      username!: string;

      @IsString() @MinLength(8)
      password!: string;

      @IsOptional() @IsString()
      displayname?: string;

      @IsOptional() @IsUrl()
      avatarUrl?: string;
    }

    🗂️ users/dto/update-user.dto.ts
    --------------------------------

    import { OmitType, PartialType } from "@nestjs/mapped-types";
    import { CreateUserDto } from "./CreateUserDto.dto";

    export class UpdateUserDto extends PartialType(OmitType(CreateUserDto, ["password"] as const)) {}

    🗂️ auth/dto/login.dto.ts
    -------------------------

    import { IsNotEmpty, IsString } from "class-validator";

    export class LoginDto {
      @IsString() @IsNotEmpty() username!: string;
      @IsString() @IsNotEmpty() password!: string;
    }

==> UpdateUserDto omits password on purpose: PATCH /users/:id must NOT write a raw password into the database
==> changing a password should be its own endpoint that hashes the new value (see the next steps list)
==> keep ValidationPipe on: whitelist: true, forbidNonWhitelisted: true (a client sending role: "admin" gets a 400)

(8) users service: the changes
--------------------------------
    🗂️ users/users.service.ts
    --------------------------

    async createUser(dto: CreateUserDto): Promise<UserDocument> {
      return new this.userModel(dto).save();
    }

    findByUsernameWithPassword(username: string) {
      return this.userModel.findOne({ username }).select("+password").exec();
    }

    async deleteUser(id: string) {
      if (!isValidObjectId(id)) throw new BadRequestException("Invalid user id");
      const deleted = await this.userModel.findByIdAndDelete(id).exec();
      if (!deleted) throw new NotFoundException(`User ${id} not found`);
      return { message: "User deleted" };
    }

==> .select("+password") adds the hidden field back, ONLY where you need it (login)
==> the existing getUsers, getUserById, updateUser (with { new: true, runValidators: true }) stay as they are
==> add exports: [UsersService] to UsersModule so AuthModule can use it

(9) auth service: register and login
--------------------------------------
    🗂️ auth/auth.service.ts
    ------------------------

    import { Injectable, UnauthorizedException } from "@nestjs/common";
    import { JwtService } from "@nestjs/jwt";
    import * as argon2 from "argon2";
    import { UsersService } from "../users/users.service";
    import { CreateUserDto } from "../users/dto/CreateUserDto.dto";
    import { LoginDto } from "./dto/login.dto";

    @Injectable()
    export class AuthService {
      constructor(
        private readonly usersService: UsersService,
        private readonly jwtService: JwtService,
      ) {}

      async register(dto: CreateUserDto) {
        const hash = await argon2.hash(dto.password);
        const user = await this.usersService.createUser({ ...dto, password: hash });
        const { password, ...safeUser } = user.toObject();   // never return the hash
        return safeUser;
      }

      async login(dto: LoginDto) {
        const user = await this.usersService.findByUsernameWithPassword(dto.username);
        const valid = user ? await argon2.verify(user.password, dto.password) : false;
        if (!user || !valid) {
          throw new UnauthorizedException("Invalid credentials");
        }
        const payload = { sub: user._id.toString(), username: user.username, role: user.role };
        return { access_token: await this.jwtService.signAsync(payload) };
      }
    }

==> the same message for "wrong username" and "wrong password": do not tell an attacker which one failed
==> a duplicate username throws E11000: your MongoExceptionFilter turns it into 409 Conflict
==> the payload carries only sub, username, role: small and not secret

(10) auth module and controller
---------------------------------
    🗂️ auth/auth.module.ts
    ------------------------

    import { Module } from "@nestjs/common";
    import { ConfigService } from "@nestjs/config";
    import { JwtModule } from "@nestjs/jwt";
    import { UsersModule } from "../users/users.module";
    import { AuthController } from "./auth.controller";
    import { AuthService } from "./auth.service";

    @Module({
      imports: [
        UsersModule,
        JwtModule.registerAsync({
          global: true,
          inject: [ConfigService],
          useFactory: (config: ConfigService) => ({
            secret: config.getOrThrow<string>("JWT_SECRET"),
            signOptions: { expiresIn: Number(config.get("JWT_EXPIRES_IN_SECONDS") ?? 900) },
          }),
        }),
      ],
      controllers: [AuthController],
      providers: [AuthService],
    })
    export class AuthModule {}

    🗂️ auth/auth.controller.ts
    ---------------------------

    @Controller("auth")
    export class AuthController {
      constructor(private readonly authService: AuthService) {}

      @Post("register")
      register(@Body() dto: CreateUserDto) { return this.authService.register(dto); }

      @Post("login")
      @HttpCode(200)
      login(@Body() dto: LoginDto) { return this.authService.login(dto); }

      @UseGuards(AuthGuard)
      @Get("profile")
      profile(@CurrentUser() user: JwtPayload) { return user; }
    }

==> global: true makes JwtService available everywhere, so the guard works in UsersModule too (needs a recent @nestjs/jwt: check the docs for your version)
==> the number of seconds avoids a known TypeScript typing problem with expiresIn strings in some versions
==> import AuthModule in AppModule, next to ConfigModule and MongooseModule
==> register and login have NO guard: they are public
==> POST returns 201 by default, @HttpCode(200) makes login return 200

(11) the guard
----------------
    🗂️ auth/auth.guard.ts
    ----------------------

    import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from "@nestjs/common";
    import { JwtService } from "@nestjs/jwt";
    import { Request } from "express";

    @Injectable()
    export class AuthGuard implements CanActivate {
      constructor(private readonly jwtService: JwtService) {}

      async canActivate(context: ExecutionContext): Promise<boolean> {
        const request = context.switchToHttp().getRequest<Request>();
        const token = this.extractToken(request);
        if (!token) throw new UnauthorizedException("Missing token");

        try {
          request["user"] = await this.jwtService.verifyAsync(token);
        } catch {
          throw new UnauthorizedException("Invalid or expired token");
        }
        return true;
      }

      private extractToken(request: Request): string | undefined {
        const [type, token] = request.headers.authorization?.split(" ") ?? [];
        return type === "Bearer" ? token : undefined;
      }
    }

==> verifyAsync checks the signature AND the expiry, and returns the payload
==> the payload is stored on request.user so the controller can read it
==> the header must be exactly: Authorization: Bearer <token>

(12) current user decorator and payload type
----------------------------------------------
    🗂️ auth/current-user.decorator.ts
    ----------------------------------

    import { createParamDecorator, ExecutionContext } from "@nestjs/common";

    export interface JwtPayload { sub: string; username: string; role: string; }

    export const CurrentUser = createParamDecorator(
      (_data: unknown, ctx: ExecutionContext): JwtPayload => ctx.switchToHttp().getRequest().user,
    );

(13) protected CRUD
---------------------
    🗂️ users/users.controller.ts
    -----------------------------

    @Controller("users")
    @UseGuards(AuthGuard)
    export class UsersController {
      constructor(private readonly usersService: UsersService) {}

      @Get()
      getUsers() { return this.usersService.getUsers(); }

      @Get(":id")
      getUserById(@Param("id") id: string) { return this.usersService.getUserById(id); }

      @Patch(":id")
      updateUser(@Param("id") id: string, @Body() dto: UpdateUserDto, @CurrentUser() user: JwtPayload) {
        this.assertOwnerOrAdmin(user, id);
        return this.usersService.updateUser(id, dto);
      }

      @Delete(":id")
      deleteUser(@Param("id") id: string, @CurrentUser() user: JwtPayload) {
        this.assertOwnerOrAdmin(user, id);
        return this.usersService.deleteUser(id);
      }

      private assertOwnerOrAdmin(user: JwtPayload, id: string) {
        if (user.sub !== id && user.role !== "admin") {
          throw new ForbiddenException("You can only change your own account");
        }
      }
    }

==> @UseGuards(AuthGuard) on the controller protects every route in it (401 without a valid token)
==> the POST /users route is gone: users are created through POST /auth/register
==> the owner check is authorization: a valid token alone is not enough to change someone else's data (403)
==> the id comes from the URL, the identity comes from the TOKEN: never trust a userId sent in the body
==> a role-based guard (@Roles("admin")) is the next lesson: this check is the simple version

(14) test it
--------------
# 1. register -> 201, no password in the response
curl -X POST http://localhost:3000/auth/register -H "Content-Type: application/json" \
  -d '{"username":"ali","password":"Strong#Pass1","displayname":"Ali"}'

# 2. login -> 200 { "access_token": "..." }
curl -X POST http://localhost:3000/auth/login -H "Content-Type: application/json" \
  -d '{"username":"ali","password":"Strong#Pass1"}'

# 3. without a token -> 401
curl http://localhost:3000/users

# 4. with the token -> 200
curl http://localhost:3000/users -H "Authorization: Bearer <access_token>"

# 5. update your own account -> 200 with the updated user
curl -X PATCH http://localhost:3000/users/<your-id> -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" -d '{"displayname":"Ali A"}'

# 6. update someone else's account -> 403
# 7. wrong password at login -> 401 Invalid credentials
# 8. register ali again -> 409 (duplicate, with your Mongo filter)
# 9. delete your own account -> 200 { "message": "User deleted" }
==> Postman, Bruno, or the VS Code REST client work too: set Authorization -> Bearer Token
==> the id is in the register response, or copy it from Compass

(15) status codes
-------------------
400 invalid id or body (ValidationPipe, isValidObjectId)
401 missing, invalid or expired token, or wrong credentials
403 valid token, but not allowed (not the owner)
404 user not found
409 duplicate username
==> 401 = "I don't know who you are", 403 = "I know who you are, but you can't do this"

(16) important behavior to understand
---------------------------------------
==> a JWT stays valid until it expires, even if you delete the user or change the password
==> keep access tokens short (15 minutes) and use refresh tokens for longer sessions (next lesson)
==> "logout" with only an access token is done on the client by deleting the token
==> if you need to block a token earlier, you need a server-side list or a DB check in the guard
==> a token signed with one secret is not valid after you change JWT_SECRET: all users must log in again

(17) security rules
---------------------
==> long random JWT_SECRET, in .env or a secrets manager, never in git
==> HTTPS in production (a token sent over plain HTTP can be stolen)
==> hash passwords (argon2 or bcrypt) and never log them
==> same error message for wrong user and wrong password
==> rate-limit login (@nestjs/throttler) to slow down password guessing
==> do not put sensitive data in the payload
==> frontend storage: localStorage is readable by any XSS script, an httpOnly cookie is safer but needs CSRF protection
    (your frontend experience matters here: decide it before you build the login screen)
==> enable CORS for your frontend: app.enableCors({ origin: "http://localhost:3001" })
==> verify the signing algorithm and keep the library updated

(18) common mistakes
----------------------
==> returning the password hash from register (save() ignores select: false)
==> UpdateUserDto that allows password: raw passwords written to the database
==> putting role in the register DTO: anyone can make themselves admin
==> trusting an id from the request body instead of the token's sub
==> forgetting exports: [UsersService] or global: true, then "Nest can't resolve dependencies of the AuthGuard"
==> Authorization header without the word Bearer
==> comparing passwords with === on hashes, instead of argon2.verify
==> expecting a deleted user's token to stop working immediately
==> committing .env
==> a 24-hour or longer access token with no refresh mechanism

(19) comparison with other stacks
-----------------------------------
==> Express: jsonwebtoken + an auth middleware (the same logic as the guard)
==> Spring Boot: Spring Security filter chain + JWT filter
==> NestJS guards are the equivalent of both: a class that decides if the request may continue

(20) next lessons
-------------------
==> refresh tokens (access + refresh, rotation, storing the refresh hash)
==> roles guard with a @Roles() decorator and Reflector
==> making AuthGuard global with a @Public() decorator
==> change-password endpoint that hashes the new password
==> e2e tests for login and the protected routes with Supertest



