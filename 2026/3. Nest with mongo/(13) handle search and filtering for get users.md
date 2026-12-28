(1) handle search and filtering for get users
------------------------------------------------


    users/dto/getUsersQueryDto.dto.ts
    -----------------------------------

    import { Type } from "class-transformer"
    import { IsIn, IsInt, IsOptional, IsString, Max, MaxLength, Min } from "class-validator"

    export class GetUsersQueryDto {
        @IsOptional()
        @Type(() => Number)
        @IsInt()
        @Min(1)
        page: number = 1

        @IsOptional()
        @Type(() => Number)
        @IsInt()
        @Min(5)
        @Max(100)
        limit: number = 5

        @IsOptional()
        @IsString()
        @MaxLength(50)
        search?: string;

        @IsOptional()
        @IsIn(['user', 'admin'])
        role?: string;
    }


    users/users.service.ts
    -------------------------

    import { BadRequestException, Injectable, NotFoundException } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { isValidObjectId, Model } from "mongoose";
    import { User, UserDocument } from "src/schemas/User.schema";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";
    import { GetUsersQueryDto } from "./dto/getUsersQueryDto.dto";

    @Injectable()
    export class UsersService {
        constructor(@InjectModel(User.name) private UserModel: Model<User>) { }


        async getUsers({ page, limit, search, role }: GetUsersQueryDto) {

            const filter: Record<string, unknown> = {};

            if (role) filter.role = role;

            if (search) {
                const safe = search.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
                const regex = new RegExp(safe, 'i'); // case-insensitive
                filter.$or = [{ username: regex }, { email: regex }];
            }


            const [users, total] = await Promise.all([
                this.UserModel.find(filter).select("-password").sort({ _id: -1 }).skip((page - 1) * limit).limit(limit),
                this.UserModel.countDocuments(filter)
            ])
            return {
                data: users,
                meta: { page: +page, limit: +limit, total: +total, totalPages: Math.ceil(total / limit) }

            };
        }
    }


    users/users.controller.ts
    --------------------------

    import { Body, Controller, Delete, ForbiddenException, Get, Param, Patch, Post, Query, UseGuards } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";
    import { AuthGuard } from "src/auth/auth.guard";
    import { CurrentUser } from "src/auth/current-user.decorator";
    import type { JwtPayload } from "src/auth/current-user.decorator";
    import { GetUsersQueryDto } from "./dto/getUsersQueryDto.dto";

    @Controller("users")
    @UseGuards(AuthGuard)
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Get()
        getUsers(@CurrentUser() user: JwtPayload, @Query() query: GetUsersQueryDto) {
            this.assertAdmin(user)
            return this.usersService.getUsers(query)
        }

        private assertAdmin(user: JwtPayload) {
            if (user.role !== 'admin') {
                throw new ForbiddenException('Only admins can create users');
            }
        }
    }