# Adding a Posts Module (NestJS + MongoDB)

Assumes you already have `src/auth` (`AuthGuard`, `CurrentUser`, global `JwtModule`) and `src/users` (with a `User` schema). Adjust import paths to match your project.

Rules: any logged-in user can create and read posts. Only the author or an admin can update or delete one.

## 1. Generate the files

```bash
nest g module posts
nest g controller posts --no-spec
nest g service posts --no-spec
mkdir -p src/posts/dto src/posts/schemas
```

## 2. Schema: `src/posts/schemas/post.schema.ts`

```typescript
import { Prop, Schema, SchemaFactory } from '@nestjs/mongoose';
import { HydratedDocument, Types } from 'mongoose';
import { User } from '../../users/schemas/user.schema';

export type PostDocument = HydratedDocument<Post>;

@Schema({ timestamps: true })
export class Post {
    @Prop({ required: true, trim: true })
    title!: string;

    @Prop({ required: true })
    content!: string;

    @Prop({ type: Types.ObjectId, ref: User.name, required: true, index: true })
    author!: Types.ObjectId;
}

export const PostSchema = SchemaFactory.createForClass(Post);
```

## 3. DTOs

`src/posts/dto/create-post.dto.ts`

```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsNotEmpty, IsString, MaxLength } from 'class-validator';

export class CreatePostDto {
    @ApiProperty({ example: 'My first post' })
    @IsString()
    @IsNotEmpty()
    @MaxLength(120)
    title!: string;

    @ApiProperty({ example: 'Hello from NestJS' })
    @IsString()
    @IsNotEmpty()
    @MaxLength(5000)
    content!: string;
}
```

There is no `author` field on purpose. It comes from the token.

`src/posts/dto/update-post.dto.ts`

```typescript
import { PartialType } from '@nestjs/swagger';
import { CreatePostDto } from './create-post.dto';

export class UpdatePostDto extends PartialType(CreatePostDto) {}
```

`src/posts/dto/get-posts-query.dto.ts`

```typescript
import { ApiPropertyOptional } from '@nestjs/swagger';
import { Type } from 'class-transformer';
import { IsInt, IsOptional, IsString, Max, MaxLength, Min } from 'class-validator';

export class GetPostsQueryDto {
    @ApiPropertyOptional({ default: 1 })
    @IsOptional()
    @Type(() => Number)
    @IsInt()
    @Min(1)
    page: number = 1;

    @ApiPropertyOptional({ default: 10 })
    @IsOptional()
    @Type(() => Number)
    @IsInt()
    @Min(1)
    @Max(100)
    limit: number = 10;

    @ApiPropertyOptional({ description: 'Search in the title' })
    @IsOptional()
    @IsString()
    @MaxLength(50)
    search?: string;
}
```

## 4. Service: `src/posts/posts.service.ts`

```typescript
import { ForbiddenException, Injectable, NotFoundException } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import type { JwtPayload } from '../auth/current-user.decorator';
import { CreatePostDto } from './dto/create-post.dto';
import { GetPostsQueryDto } from './dto/get-posts-query.dto';
import { UpdatePostDto } from './dto/update-post.dto';
import { Post } from './schemas/post.schema';

@Injectable()
export class PostsService {
    constructor(@InjectModel(Post.name) private postModel: Model<Post>) {}

    create(dto: CreatePostDto, user: JwtPayload) {
        return this.postModel.create({ ...dto, author: user.sub });
    }

    async findAll({ page, limit, search }: GetPostsQueryDto) {
        const filter: Record<string, unknown> = {};
        if (search) {
            const safe = search.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
            filter.title = new RegExp(safe, 'i');
        }

        const [data, total] = await Promise.all([
            this.postModel
                .find(filter)
                .populate('author', 'name') // use your user's name field
                .sort({ _id: -1 })
                .skip((page - 1) * limit)
                .limit(limit),
            this.postModel.countDocuments(filter),
        ]);

        return { data, meta: { page, limit, total, totalPages: Math.ceil(total / limit) } };
    }

    async findOne(id: string) {
        const post = await this.postModel.findById(id).populate('author', 'name');
        if (!post) throw new NotFoundException('Post not found');
        return post;
    }

    async update(id: string, dto: UpdatePostDto, user: JwtPayload) {
        const post = await this.findOwned(id, user);
        post.set(dto);
        return post.save();
    }

    async remove(id: string, user: JwtPayload) {
        const post = await this.findOwned(id, user);
        await post.deleteOne();
    }

    private async findOwned(id: string, user: JwtPayload) {
        const post = await this.postModel.findById(id);
        if (!post) throw new NotFoundException('Post not found');
        if (post.author.toString() !== user.sub && user.role !== 'admin') {
            throw new ForbiddenException('You cannot modify this post');
        }
        return post;
    }
}
```

This assumes your JWT payload has `sub` (the user ID) and `role`.

## 5. Controller: `src/posts/posts.controller.ts`

```typescript
import { Body, Controller, Delete, Get, HttpCode, Param, Patch, Post, Query, UseGuards } from '@nestjs/common';
import { ParseObjectIdPipe } from '@nestjs/mongoose';
import { ApiBearerAuth, ApiTags } from '@nestjs/swagger';
import { AuthGuard } from '../auth/auth.guard';
import { CurrentUser } from '../auth/current-user.decorator';
import type { JwtPayload } from '../auth/current-user.decorator';
import { CreatePostDto } from './dto/create-post.dto';
import { GetPostsQueryDto } from './dto/get-posts-query.dto';
import { UpdatePostDto } from './dto/update-post.dto';
import { PostsService } from './posts.service';

@ApiTags('posts')
@ApiBearerAuth()
@UseGuards(AuthGuard)
@Controller('posts')
export class PostsController {
    constructor(private readonly postsService: PostsService) {}

    @Post()
    create(@Body() dto: CreatePostDto, @CurrentUser() user: JwtPayload) {
        return this.postsService.create(dto, user);
    }

    @Get()
    findAll(@Query() query: GetPostsQueryDto) {
        return this.postsService.findAll(query);
    }

    @Get(':id')
    findOne(@Param('id', ParseObjectIdPipe) id: string) {
        return this.postsService.findOne(id);
    }

    @Patch(':id')
    update(
        @Param('id', ParseObjectIdPipe) id: string,
        @Body() dto: UpdatePostDto,
        @CurrentUser() user: JwtPayload,
    ) {
        return this.postsService.update(id, dto, user);
    }

    @Delete(':id')
    @HttpCode(204)
    remove(@Param('id', ParseObjectIdPipe) id: string, @CurrentUser() user: JwtPayload) {
        return this.postsService.remove(id, user);
    }
}
```

### Auth check for creating posts

`@UseGuards(AuthGuard)` on the class protects every route, including `POST /posts`. Without a valid token you get `401`. The author always comes from the token.

**Optional: public reading.** Remove `@UseGuards` and `@ApiBearerAuth()` from the class, then add both to `create`, `update` and `remove`:

```typescript
@Post()
@UseGuards(AuthGuard)
@ApiBearerAuth()
create(@Body() dto: CreatePostDto, @CurrentUser() user: JwtPayload) {
    return this.postsService.create(dto, user);
}
```

**Optional: only admins can create.** Add this at the start of `create`, and import `ForbiddenException` from `@nestjs/common`:

```typescript
if (user.role !== 'admin') {
    throw new ForbiddenException('Only admins can create posts');
}
```

## 6. Module: `src/posts/posts.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { MongooseModule } from '@nestjs/mongoose';
import { PostsController } from './posts.controller';
import { PostsService } from './posts.service';
import { Post, PostSchema } from './schemas/post.schema';

@Module({
    imports: [MongooseModule.forFeature([{ name: Post.name, schema: PostSchema }])],
    controllers: [PostsController],
    providers: [PostsService],
})
export class PostsModule {}
```

Check that `PostsModule` is in the `imports` of `AppModule` (the CLI adds it for you). Your `ValidationPipe` should use `{ transform: true, whitelist: true }`.

## 7. Test in Swagger (`/api`)

1. Log in and click **Authorize**.
2. Create a post (`201`).
3. List posts with `page` and `search` (`200`).
4. Update your own post (`200`).
5. Log in as another normal user and try to delete it (`403`).
6. Delete it as the author or an admin (`204`).
7. Request the deleted post (`404`).

### Getting `401 Missing token`?

1. Check that the route has `@ApiBearerAuth()`, and that `main.ts` calls `.addBearerAuth()`.
2. Run `POST /auth/login`, click **Authorize** and paste the token without `Bearer` or quotes.
3. The generated `curl` command should contain `Authorization: Bearer ...`.
4. To keep the token after a page refresh, use this in `main.ts`:

```typescript
SwaggerModule.setup('api', app, documentFactory, {
    swaggerOptions: { persistAuthorization: true },
});
```

### `Cannot read properties of undefined (reading 'sub')`?

`user` is `undefined` because the route has no `AuthGuard`. If you moved the guard off the class, `update` and `remove` each need it:

```typescript
@Patch(':id')
@UseGuards(AuthGuard)
@ApiBearerAuth()
update(
    @Param('id', ParseObjectIdPipe) id: string,
    @Body() dto: UpdatePostDto,
    @CurrentUser() user: JwtPayload,
) {
    return this.postsService.update(id, dto, user);
}
```

`remove` needs the same guard:

```typescript
@Delete(':id')
@HttpCode(204)
@UseGuards(AuthGuard)
@ApiBearerAuth()
remove(
    @Param('id', ParseObjectIdPipe) id: string,
    @CurrentUser() user: JwtPayload,
) {
    return this.postsService.remove(id, user);
}
```

A successful delete returns `204` with an empty body. If reading posts doesn't need to be public, put `@UseGuards(AuthGuard)` and `@ApiBearerAuth()` back on the whole controller so no route is missed.

If the guard is there, check that `user` is passed on to `findOwned` and that `@CurrentUser()` reads `request.user`.

## Update the Postman collection

1. Start the app, then in Postman click **Import** and paste `http://localhost:<PORT>/api-json`.
2. Generate a collection and set its `baseUrl` variable. If you customized your old collection, drag only the **posts** folder into it.
3. On the login request, add this under **Scripts → Post-response**:

```javascript
const data = pm.response.json();
if (data.accessToken) {
    pm.collectionVariables.set("token", data.accessToken);
}
```

4. On the collection's **Authorization** tab, choose **Bearer Token** and enter `{{token}}`. Set protected requests to **Inherit auth from parent**.

## Modules to build next

| Order | Module | What you will practise |
|---|---|---|
| 1 | Comments | Two relations (post and user), nested routes |
| 2 | Categories / Tags | Many-to-many relations, filtering |
| 3 | Likes | Unique compound indexes, counters |
| 4 | Uploads | File validation, cloud storage |
| 5 | Refresh tokens (in auth) | Sessions, logout, token rotation |
| 6 | Mail | Password reset, email verification |
| 7 | Notifications | Events, queues, WebSockets |

Also decide what happens to a user's posts when the user is deleted: delete them too, or keep them as "deleted user".
