(1) enable admins only to create new user
--------------------------------------------

    users/users.controller.ts
    ----------------------------

    import { Body, Controller, Delete, ForbiddenException, Get, Param, Patch, Post, UseFilters, UseGuards } from "@nestjs/common";
    import { UsersService } from "./users.service";
    import { CreateUserDto } from "./dto/CreateUserDto.dto";
    import { UpdateUserDto } from "./dto/UpdateUserDto.dto";
    import { AuthGuard } from "src/auth/auth.guard";
    import { CurrentUser } from "src/auth/current-user.decorator";
    import type { JwtPayload } from "src/auth/current-user.decorator";

    @Controller("users")
    @UseGuards(AuthGuard)
    export class UsersController {

        constructor(private readonly usersService: UsersService) { }


        @Post()
        createUser(@Body() createUserDto: CreateUserDto, @CurrentUser() user: JwtPayload) {

            // if creator not admin throw error
            if (user.role !== 'admin') {
                throw new ForbiddenException('Only admins can create users');
            }
            return this.usersService.createUser(createUserDto)
        }

    }


    auth/current-user.decorator.ts
    --------------------------------

    import { createParamDecorator, ExecutionContext } from "@nestjs/common";

    export interface JwtPayload { sub: string; username: string; role: string; }

    export const CurrentUser = createParamDecorator(
        (_data: unknown, ctx: ExecutionContext): JwtPayload => ctx.switchToHttp().getRequest().user,
    );