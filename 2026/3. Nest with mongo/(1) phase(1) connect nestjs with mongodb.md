(1) install project
---------------------
==> nest new nest-mongo-practical

(2) install mongoose
---------------------
==> npm i @nestjs/mongoose mongoose

(3) import the MongooseModule into the root AppModule (connects your NestJS app to a MongoDB database at startup)
--------------------------------------------------------
==> nest_mongo_tutorial: is db name
==> test: db user name
==> test123: db user password

    🗂️ app.module.ts
    -----------------

    import { Module } from '@nestjs/common';
    import { MongooseModule } from '@nestjs/mongoose';

    @Module({
        imports: [MongooseModule.forRoot('mongodb://test:test123@127.0.0.1/nest_mongo_tutorial')],
    })

    export class AppModule {}


(4) create user schema
-----------------------

    🗂️ schemas/User.schema.ts
    ------------------------

    import { Schema, Prop, SchemaFactory } from "@nestjs/mongoose";

    @Schema()
    export class User {

        @Prop({ rquired: true, unique: true })
        username: string;

        @Prop({ required: false })
        displayname?: string;

        @Prop({ required: false })
        avatarUrl?: string;
    }

    export const UserSchema = SchemaFactory.createForClass(User)


(5) create user module (define what schema will user module use)
------------------------

    🗂️ users/users.module.ts
    -----------------------

    import { Module } from "@nestjs/common";
    import { MongooseModule } from "@nestjs/mongoose";
    import { User, UserSchema } from "src/schemas/User.schema";

    @Module({
        imports: [
            MongooseModule.forFeature([
                { name: User.name, schema: UserSchema }
            ])
        ]
    })
    export class UserModule { }


(6) import user module in app.module.ts
------------------------------------------

    🗂️ app.module.ts
    ---------------

    import { Module } from '@nestjs/common';
    import { MongooseModule } from '@nestjs/mongoose';
    import { UserModule } from './users/users.module';

    @Module({
        imports: [MongooseModule.forRoot("mongodb://test:test123@127.0.0.1/nest_mongo_tutorial"), UserModule],
        controllers: [],
        providers: [],
    })
    export class AppModule { }


(7) create user service
-------------------------

    users/users.service.ts
    -----------------------

    import { Injectable } from "@nestjs/common";
    import { InjectModel } from "@nestjs/mongoose";
    import { Model } from "mongoose";
    import { User } from "src/schemas/User.schema";

    @Injectable()
    export class UsersService {
        constructor(@InjectModel(User.name) private UserModel: Model<User>) { }
    }

(8) import user service in user module
---------------------------------------

    users/users.module.ts
    ------------------------

    import { Module } from "@nestjs/common";
    import { MongooseModule } from "@nestjs/mongoose";
    import { User, UserSchema } from "src/schemas/User.schema";
    import { UsersService } from "./users.service";

    @Module({
        imports: [
            MongooseModule.forFeature([
                { name: User.name, schema: UserSchema }
            ])
        ],
        providers: [UsersService] // here
    })
    export class UserModule { }