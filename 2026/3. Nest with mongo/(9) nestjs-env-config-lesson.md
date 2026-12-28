(1) the idea
--------------
==> config = values that change between machines (secrets, database address, port, frontend origin)
==> keep them OUT of the code: put them in environment variables
==> flow:
    1. ConfigModule reads .env when the app boots
    2. a schema checks every value
    3. something missing or wrong -> the app does NOT start
    4. code reads the values with ConfigService
==> fail at startup, not on the first user request

(2) packages
--------------
npm i @nestjs/config joi
==> @nestjs/config: read .env
==> joi: describe and validate the variables

(3) .env and .env.example
---------------------------
    🗂️ .env  (real values, never in git)
    -------------------------------------

    PORT=3000
    MONGO_URI=mongodb://localhost:27017/nest_app
    JWT_SECRET=put-a-long-random-string-here-at-least-32-chars
    JWT_EXPIRES_IN_SECONDS=900
    CORS_ORIGIN=http://localhost:3001

    🗂️ .env.example  (commit this one)
    -----------------------------------

    PORT=3000
    MONGO_URI=
    JWT_SECRET=
    JWT_EXPIRES_IN_SECONDS=900
    CORS_ORIGIN=http://localhost:3001

    🗂️ .gitignore
    --------------

    .env
    .env.*
    !.env.example

==> use your own database address and name in MONGO_URI
==> .env.example tells a teammate which variables are needed, without any secrets
==> if a secret was ever committed, change it: deleting the file does not remove it from git history

(4) validation schema
-----------------------
    🗂️ config/env.validation.ts
    ----------------------------

    import * as Joi from "joi";

    export const envValidationSchema = Joi.object({
      NODE_ENV: Joi.string().valid("development", "test", "production").default("development"),
      PORT: Joi.number().port().default(3000),
      MONGO_URI: Joi.string().required(),
      JWT_SECRET: Joi.string().min(32).required(),
      JWT_EXPIRES_IN_SECONDS: Joi.number().integer().positive().default(900),
      CORS_ORIGIN: Joi.string().uri().default("http://localhost:3001"),
    });

==> required(): the app refuses to start without it
==> default(): used when the variable is not set
==> JWT_EXPIRES_IN_SECONDS=15m is rejected, because it is not a number
==> no default for JWT_SECRET: a default secret is a public secret

(5) app module
----------------
    🗂️ app.module.ts
    -----------------

    import { Module } from "@nestjs/common";
    import { ConfigModule, ConfigService } from "@nestjs/config";
    import { MongooseModule } from "@nestjs/mongoose";
    import { envValidationSchema } from "./config/env.validation";
    import { AuthModule } from "./auth/auth.module";
    import { UsersModule } from "./users/users.module";

    @Module({
      imports: [
        ConfigModule.forRoot({
          isGlobal: true,
          envFilePath: [`.env.${process.env.NODE_ENV ?? "development"}`, ".env"],
          validationSchema: envValidationSchema,
        }),
        MongooseModule.forRootAsync({
          inject: [ConfigService],
          useFactory: (config: ConfigService) => ({
            uri: config.getOrThrow<string>("MONGO_URI"),
          }),
        }),
        UsersModule,
        AuthModule,
      ],
    })
    export class AppModule {}

==> isGlobal: true means you do not import ConfigModule again in other modules
==> forRootAsync waits for ConfigService, so replace your old MongooseModule.forRoot(...)
==> keep any other imports you already have

(6) main.ts
-------------
    🗂️ main.ts
    -----------

    import { ValidationPipe } from "@nestjs/common";
    import { ConfigService } from "@nestjs/config";
    import { NestFactory } from "@nestjs/core";
    import { AppModule } from "./app.module";

    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      const config = app.get(ConfigService);

      app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
      app.enableCors({ origin: config.getOrThrow<string>("CORS_ORIGIN") });

      await app.listen(config.getOrThrow<number>("PORT"));
    }
    bootstrap();

==> keep your other global setup, such as useGlobalFilters for the Mongo filter

(7) files per environment
---------------------------
==> .env.development, .env.test, .env.production: different values, same names
==> with the array in (5), the first file that has a variable wins
==> a real environment variable (set by the server or terminal) beats every file
==> set NODE_ENV in the start command, not inside .env: it is needed to choose the file
    Mac / Linux: NODE_ENV=production node dist/main
==> in production, prefer variables or a secrets manager from your host instead of a file

(8) typed config (optional)
-----------------------------
    🗂️ config/jwt.config.ts
    ------------------------

    import { registerAs } from "@nestjs/config";

    export default registerAs("jwt", () => ({
      secret: process.env.JWT_SECRET!,
      expiresIn: Number(process.env.JWT_EXPIRES_IN_SECONDS ?? 900),
    }));

    🗂️ auth/auth.module.ts  (JwtModule part)
    -----------------------------------------

    JwtModule.registerAsync({
      global: true,
      inject: [jwtConfig.KEY],
      useFactory: (jwt: ConfigType<typeof jwtConfig>) => ({
        secret: jwt.secret,
        signOptions: { expiresIn: jwt.expiresIn },
      }),
    }),

==> import { ConfigType } from "@nestjs/config" and jwtConfig from "../config/jwt.config"
==> add load: [jwtConfig] inside ConfigModule.forRoot
==> benefit: autocomplete, and a typo like jwt.secrt is a compile error

(9) test it
-------------
# 1. remove JWT_SECRET from .env, start -> the app fails and names JWT_SECRET
# 2. JWT_SECRET=abc -> fails: too short
# 3. JWT_EXPIRES_IN_SECONDS=15m -> fails: must be a number
# 4. PORT=4000 -> the app listens on 4000
# 5. git status -> .env is not listed, .env.example is
==> restart the app after editing .env
==> if a change has no effect, check for a variable with the same name in your terminal
==> if git still tracks .env: git rm --cached .env

(10) common mistakes
----------------------
==> committing .env
==> reading process.env before the config is loaded
==> writing secrets or addresses directly in the code
==> forgetting to add a new variable to the schema and .env.example
==> a default value for a secret
==> printing the whole config in the logs
