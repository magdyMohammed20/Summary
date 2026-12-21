(1) create user dto
----------------------

    🗂️ users/CreateUserDto.dto.ts
    ----------------------------

    export class CreateUserDto {
        username: string;
        displayname?: string;
        avatarUrl?: string;
    }

(2) use the CreateUserDto inside user service
-------------------------------------------------

    🗂️ users/users.service.ts
    --------------------------

    import { Injectable } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { Model } from "mongoose";
    import { User } from "src/schemas/User.schema";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Injectable()
    export class UsersService {
        constructor(@InjectModel(User.name) private UserModel: Model<User>) { }

        async createUser(createUserDto: CreateUserDto): Promise<User> {
            const createdUser = new this.UserModel(createUserDto)
            return createdUser.save()
        }
    }

(3) install class-validator and class-transformer
--------------------------------------------------
==> npm i class-validator class-transformer


(4) use class validator in create user dto
----------------------------------------------


    🗂️ users/dto/CreateUserDto.dto.ts
    -------------------------------

    import { IsNotEmpty, IsOptional, IsString } from "class-validator";

    export class CreateUserDto {

        @IsString()
        @IsNotEmpty()
        username: string;

        @IsOptional()
        @IsString()
        displayname?: string;

        @IsOptional()
        @IsString()
        avatarUrl?: string;
    }

(5) Create User controller and import in user module
-----------------------------------------------------

    🗂️ users/users.controller.ts
    ------------------------------

    import { Controller, Post } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Controller("users")
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Post()
        createUser(payload: CreateUserDto) {
            this.usersService.createUser(payload)
        }
    }


    🗂️ users/users.module.ts
    --------------------------

    import { Module } from "@nestjs/common";
    import { MongooseModule } from "@nestjs/mongoose";
    import { User, UserSchema } from "src/schemas/User.schema";
    import { UsersService } from "./users.service";
    import { UsersController } from "./users.controller";

    @Module({
        imports: [
            MongooseModule.forFeature([
                { name: User.name, schema: UserSchema }
            ])
        ],
        providers: [UsersService],
        controllers: [UsersController] // here
    })
    export class UserModule { }


(6) enable the validation globally
-----------------------------------

    🗂️ main.ts
    --------------------------

    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';
    import { ValidationPipe } from '@nestjs/common';

    async function bootstrap() {
        const app = await NestFactory.create(AppModule);
        app.useGlobalPipes(new ValidationPipe()) // add this
        await app.listen(process.env.PORT ?? 3000);
    }
    bootstrap();


(7) instead of (6) can enable the validation across the endpoint only
----------------------------------------------------------------------

    🗂️ users/users.controller.ts
    ---------------------------

    import { Body, Controller, Post, UsePipes, ValidationPipe } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Controller("users")
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Post()
        @UsePipes(new ValidationPipe()) // add this
        createUser(@Body() createUserDto: CreateUserDto) {
            this.usersService.createUser(payload)
        }
    }

(8) now can use (http://localhost:3000/users) post request from postman and will insert the data too can see the change on the db by run 
    (mongosh "mongodb://test:test123@127.0.0.1:27017/nest_mongo_tutorial?authSource=nest_mongo_tutorial")
    then run (db.users.find())