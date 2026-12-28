(1) handle pagination for get all users
-----------------------------------------

    users/dto/pagination.dto.ts
    ----------------------------

    import { Type } from "class-transformer"
    import { IsInt, IsOptional, Max, Min } from "class-validator"

    export class PaginationDto {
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
    }


    users/users.service.ts
    -------------------------

    import { BadRequestException, Injectable, NotFoundException } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { isValidObjectId, Model } from "mongoose";
    import { User, UserDocument } from "src/schemas/User.schema";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";
    import { PaginationDto } from "./dto/pagination.dto";

    @Injectable()
    export class UsersService {
        constructor(@InjectModel(User.name) private UserModel: Model<User>) { }

        async getUsers({ page, limit }: PaginationDto) {
            const [users, total] = await Promise.all([
                this.UserModel.find().select("-password").sort({ _id: -1 }).skip((page - 1) * limit).limit(limit),
                this.UserModel.countDocuments()
            ])
            return {
                data: users,
                meta: { page: +page, limit: +limit, total: +total, totalPages: Math.ceil(total / limit) }

            };
        }

    }


    users/users.controller.ts
    ---------------------------

    import { Body, Controller, Delete, ForbiddenException, Get, Param, Patch, Post, Query, UseFilters, UseGuards } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";
    import { AuthGuard } from "src/auth/auth.guard";
    import { CurrentUser } from "src/auth/current-user.decorator";
    import type { JwtPayload } from "src/auth/current-user.decorator";
    import { PaginationDto } from "./dto/pagination.dto";

    @Controller("users")
    @UseGuards(AuthGuard)
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }

        @Get()
        getUsers(@CurrentUser() user: JwtPayload, @Query() query: PaginationDto) {
            this.assertAdmin(user)
            return this.usersService.getUsers(query)
        }

        private assertAdmin(user: JwtPayload) {
            if (user.role !== 'admin') {
                throw new ForbiddenException('Only admins can create users');
            }
        }
    }