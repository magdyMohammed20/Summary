(1) get all users
-------------------


    🗂️ users/users.service.ts
    ---------------------------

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

        // we add this
        async getUsers(): Promise<User[]> {
            const users = await this.UserModel.find()
            return users;
        }
    }


    🗂️ users/users.controller.ts
    -----------------------------

    import { Body, Controller, Get, Post } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Controller("users")
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Post()
        createUser(@Body() createUserDto: CreateUserDto) {
            console.log(createUserDto)
            return this.usersService.createUser(createUserDto)
        }

        // add this
        @Get()
        getUsers() {
            return this.usersService.getUsers()
        }
    }

(2) get user by id
--------------------

    🗂️ users/users.service.ts
    ---------------------------

    import { BadRequestException, Injectable, NotFoundException } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { isValidObjectId, Model } from "mongoose";
    import { User } from "src/schemas/User.schema";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Injectable()
    export class UsersService {
        constructor(@InjectModel(User.name) private UserModel: Model<User>) { }

        async createUser(createUserDto: CreateUserDto): Promise<User> {
            const createdUser = new this.UserModel(createUserDto)
            return createdUser.save()
        }

        async getUsers(): Promise<User[]> {
            const users = await this.UserModel.find()
            return users;
        }

        // we add this
        async getUserById(id: string): Promise<User> {

            // can use mongoose.Types.ObjectId.isValid(id) instead
            if (!isValidObjectId(id)) {
                throw new BadRequestException("invalid user id")
            }
            const user = await this.UserModel.findById(id);
            if (!user) {
                throw new NotFoundException(`User ${id} not found`);
            }
            return user;
        }
    }

    🗂️ users/users.controller.ts
    -----------------------------

    import { Body, Controller, Get, Param, Post } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";

    @Controller("users")
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Post()
        createUser(@Body() createUserDto: CreateUserDto) {
            return this.usersService.createUser(createUserDto)
        }

        @Get()
        getUsers() {
            return this.usersService.getUsers()
        }

        // add this
        @Get(":id")
        getUserById(@Param("id") id: string) {
            return this.usersService.getUserById(id)
        }
    }