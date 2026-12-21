(1) handle update user
-----------------------
==> create update user dto
==> handle controller 
==> handle service

    🗂️ users/dto/UpdateUserDto.dto.ts
    ----------------------------------

    import { IsOptional, IsString } from "class-validator";

    export class UpdateUserDto {

        @IsOptional()
        @IsString()
        displayname?: string;

        @IsOptional()
        @IsString()
        avatarUrl?: string;
    }


    🗂️ users/users.controller.ts
    ------------------------------

    import { Body, Controller, Get, Param, Patch, Post } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";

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


        @Get(":id")
        getUserById(@Param("id") id: string) {
            return this.usersService.getUserById(id)
        }

        // add this
        @Patch(":id")
        updateUser(@Param("id") id: string, @Body() updateUserDto: UpdateUserDto) {
            return this.usersService.updateUser(id, updateUserDto)
        }
    }


    🗂️ users/users.service.ts
    ---------------------------

    import { BadRequestException, Injectable, NotFoundException } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { isValidObjectId, Model } from "mongoose";
    import { User } from "src/schemas/User.schema";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";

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

        async getUserById(id: string): Promise<User> {
            // can use mongoose.Types.ObjectId.isValid(id) instead
            if (!isValidObjectId(id)) {
                throw new BadRequestException("invalid user id")
            }

            const user = await this.UserModel.findById(id)
            if (!user) {
                throw new NotFoundException(`User ${id} not found`);
            }
            return user;
        }

        // add this
        async updateUser(id: string, updateUserDto: UpdateUserDto) {
            if (!isValidObjectId(id)) {
                throw new BadRequestException("invalid user id")
            }

            // (new: true) for return the updated document values after request fulfilled 
            const updatedUser = await this.UserModel.findByIdAndUpdate(id, updateUserDto , {new: true})

            if (!updatedUser) {
                throw new NotFoundException(`User ${id} not found`)
            }
            return updatedUser
        }
    }