(1) install swagger : npm i --save @nestjs/swagger@11

(2) handle the swagger module
-------------------------------

    main.ts
    ----------

    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';
    import { ValidationPipe } from '@nestjs/common';
    import { ConfigService } from '@nestjs/config';
    import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger'; // 1


    async function bootstrap() {
    const app = await NestFactory.create(AppModule);
    const config = app.get(ConfigService)


    app.useGlobalPipes(new ValidationPipe())
    app.enableCors();

    // 2
    const swaggerConfig = new DocumentBuilder()
        .setTitle('')
        .setDescription('The Users API description')
        .setVersion('1.0')
        .addTag('users')
        .build();
    const documentFactory = () => SwaggerModule.createDocument(app, swaggerConfig); // 3
    SwaggerModule.setup('api', app, documentFactory); // 4
    await app.listen(config.getOrThrow<number>("PORT"));
    }
    bootstrap();


(3) can run (http://localhost:3000/api) for see the docs


(4) describe the dto's in swagger by add @ApiProperty()
---------------------------------------------------------

    import { ApiProperty } from "@nestjs/swagger";
    import { IsNotEmpty, IsString } from "class-validator";

    export class LoginDto {
        // add this
        @ApiProperty({ description: 'Matches user name', example: 'Mego34' })
        @IsString()
        @IsNotEmpty()
        username: string;

        // add this
        @ApiProperty({ description: 'Matches user password' })
        @IsString()
        @IsNotEmpty()
        password: string;
    }

(5) if need to describe dto that inherits another dto just imports (OmitType, PartialType) from (@nestjs/swagger) instead of (@nestjs/mapped-types)
--------------

    import { CreateUserDto } from "./CreateUserDto.dto";
    //import { OmitType, PartialType } from "@nestjs/mapped-types";
    import { OmitType, PartialType } from "@nestjs/swagger";

    export class UpdateUserDto extends PartialType(OmitType(CreateUserDto, ["password"] as const)) { }


(6) optional properties in dto
----------------------------------

    import { ApiPropertyOptional } from "@nestjs/swagger";
    import { Type } from "class-transformer"
    import { IsIn, IsInt, IsOptional, IsString, Max, MaxLength, Min } from "class-validator"

    export class GetUsersQueryDto {
        @ApiPropertyOptional({ description: 'Matches query page', example: 1 })
        @IsOptional()
        @Type(() => Number)
        @IsInt()
        @Min(1)
        page: number = 1

        @ApiPropertyOptional({ description: 'Matches query limit', example: 5 })
        @IsOptional()
        @Type(() => Number)
        @IsInt()
        @Min(5)
        @Max(100)
        limit: number = 5

        @ApiPropertyOptional({ description: 'Matches query search', example: "Magdy" })
        @IsOptional()
        @IsString()
        @MaxLength(50)
        search?: string;

        @ApiPropertyOptional({ description: 'Matches query role', example: "user" })
        @IsOptional()
        @IsIn(['user', 'admin'])
        role?: string;
    }


(7) describe api operation in controller
-------------------------------------------

    import { ApiOperation } from "@nestjs/swagger";

    @ApiOperation({
        summary: 'Update a user',
        description: 'All fields are optional. The password cannot be changed here.',
    })
    @Patch(":id")
    updateUser(@Param("id") id: string, @Body() updateUserDto: UpdateUserDto, @CurrentUser() user: JwtPayload) {
        this.assertOwnerOrAdmin(user, id);
        return this.usersService.updateUser(id, updateUserDto)
    }

(9) handle enum in swagger
-----------------------------

    @ApiOperation({
        summary: "Get All Users if admin",
        description: "To Get All Users For admins only"
    })
    @ApiQuery({ name: 'role', enum: ["user", "admin"] }) // add this for prevent to enter another values
    @Get()
    getUsers(@CurrentUser() user: JwtPayload, @Query() query: GetUsersQueryDto) {
        this.assertAdmin(user)
        return this.usersService.getUsers(query)
    }


(10) handle the authorization using the token in swagger
---------------------------------------------------------

    main.ts
    ---------

    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';
    import { ValidationPipe } from '@nestjs/common';
    import { ConfigService } from '@nestjs/config';
    import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';


    async function bootstrap() {
        const app = await NestFactory.create(AppModule);
        const config = app.get(ConfigService)

        // ensure add transform and whitelist
        app.useGlobalPipes(new ValidationPipe({ transform: true, whitelist: true }))
        app.enableCors();


        const swaggerConfig = new DocumentBuilder()
            .setTitle('')
            .addBearerAuth() // add this for display the authoize button in swagger
            .setDescription('The Users API description')
            .setVersion('1.0')
            .addTag('users APIs')
            .build();
        const documentFactory = () => SwaggerModule.createDocument(app, swaggerConfig);
        SwaggerModule.setup('api', app, documentFactory); // 4
        await app.listen(config.getOrThrow<number>("PORT"));
    }
    bootstrap();


    config/public.decorator.ts
    ---------------------------

    import { SetMetadata } from "@nestjs/common";

    // public.decorator.ts
    export const Public = () => SetMetadata('isPublic', true);


    auth/auth.guard.ts
    ---------------------

    import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from "@nestjs/common";
    import { Reflector } from "@nestjs/core";
    import { JwtService } from "@nestjs/jwt";
    import { Request } from "express";

    @Injectable()
    export class AuthGuard implements CanActivate {
        constructor(private readonly jwtService: JwtService, private reflector: Reflector) { }


        async canActivate(context: ExecutionContext): Promise<boolean> {

            ///////// add this /////////////
            const isPublic = this.reflector.getAllAndOverride<boolean>('isPublic', [
                context.getHandler(),
                context.getClass(),
            ]);
            if (isPublic) return true;
            ///////////////////////////////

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


    auth/auth.controller.ts
    ------------------------

    import { Body, Controller, Get, HttpCode, Post, UseGuards } from "@nestjs/common";
    import { AuthService } from "./auth.service";
    import { CreateUserDto } from "src/users/dto/CreateUserDto.dto";
    import { LoginDto } from "./dto/login.dto";
    import { AuthGuard } from "./auth.guard";
    import { CurrentUser } from "./current-user.decorator";
    import type { JwtPayload } from "./current-user.decorator";
    import { Public } from "src/config/public.decorator";

    @Controller("auth")
    export class AuthController {
        constructor(private readonly authService: AuthService) { }

        @Post("register")
        register(@Body() dto: CreateUserDto) { return this.authService.register(dto); }

        @Public() // add this
        @Post("login")
        @HttpCode(200)
        login(@Body() dto: LoginDto) { return this.authService.login(dto); }

        @UseGuards(AuthGuard)
        @Get("profile")
        profile(@CurrentUser() user: JwtPayload) { return user; }
    }


