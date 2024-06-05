st-api-core uses [zod](https://zod.dev) for validation.

## zDto function

This function is used to created a DTO class with a zod schema. Example:

```typescript
import { zDto } from '@st-api/core';
import { z } from 'zod';

const UserDtoSchema = z.object({
  id: z.number(),
  name: z.string(),
});

export class UserDto extends zDto(UserDtoSchema) {}
```

This will be used later to validate data received in your API.

## ZBody decorator

This decorator is used to parse and validate a body from the request.

```typescript
import { zDto, ZBody } from '@st-api/core';
import { z } from 'zod';
import { Controller } from '@nestjs/common';

const UserDtoSchema = z.object({
  id: z.number(),
  name: z.string(),
});

export class UserDto extends zDto(UserDtoSchema) {}

@Controller()
export class UserController {
  @Post()
  createUser(@ZBody() body: UserDto) {
    // Do stuff here
  }
}
```

It also can be used with a zod schema directly:

```typescript
import { ZBody } from '@st-api/core';
import { z } from 'zod';
import { Controller } from '@nestjs/common';

const UserDto = z.object({
  id: z.number(),
  name: z.string(),
});

type UserDto = z.infer<typeof UserDto>;

@Controller()
export class UserController {
  @Post()
  createUser(@ZBody(UserDto) body: UserDto) {
    // Do stuff here
  }
}
```

But our recommendation is to always use a ZDto.