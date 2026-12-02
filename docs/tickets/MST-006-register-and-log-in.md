# MST-006 · Register and log in, with hashed passwords

**Epic:** Features · **Type:** Story · **Estimate:** 3–4 sessions
**Pattern:** Entity, value objects, use cases, ports and adapters, in-memory adapter
**Depends on:** MST-001 (the NestJS API exists and `npm test` runs its tests)

## User story

As a user, I want to create an account with my email and a password, and then log in
with them, so that only I can use my Misti.

## What you will learn

This is the first ticket with real **hexagonal architecture**. You build the same
feature in three layers, from the inside out:

1. **Domain:** the rules of Misti (what a valid email is, what a user is). Pure
   TypeScript: no NestJS, no database.
2. **Application:** the use cases (`RegisterUser`, `LogIn`). They say *what* happens,
   and declare **ports**: the things they need from outside (store users, hash
   passwords) without knowing *how*.
3. **Infrastructure:** the adapters that fill the ports (an in-memory repository, a
   scrypt hasher) and the HTTP controller.

The proof that it works: in MST-007 you replace the in-memory repository with PostgreSQL,
and **not one line** of the domain or the use cases changes.

## The board

```
POST /auth/register ─┐                          ┌─► domain: Email, PlainPassword, User
POST /auth/login ────┴─► AuthController ──► use case ─┤
                         (adapter in)               ├─► port UserRepository ◄── InMemoryUserRepository
                                                    └─► port PasswordHasher ◄── ScryptPasswordHasher
                                                                                 (adapters out)
```

Dependencies always point inward: the controller knows the use cases, the adapters know
the ports, and the domain knows nobody.

```
apps/api/
├── src/
│   ├── app.module.ts                       (edit: import AuthModule)
│   └── auth/
│       ├── auth.module.ts                  wiring: which adapter fills which port
│       ├── domain/
│       │   ├── auth-errors.ts
│       │   ├── email.ts
│       │   ├── plain-password.ts
│       │   └── user.ts
│       ├── application/
│       │   ├── ports/
│       │   │   ├── password-hasher.ts
│       │   │   └── user-repository.ts
│       │   ├── testing/
│       │   │   └── fake-password-hasher.ts
│       │   ├── register-user.ts
│       │   ├── register-user.spec.ts
│       │   ├── log-in.ts
│       │   └── log-in.spec.ts
│       └── infrastructure/
│           ├── http/
│           │   └── auth.controller.ts
│           ├── in-memory-user-repository.ts
│           ├── scrypt-password-hasher.ts
│           └── scrypt-password-hasher.spec.ts
└── test/
    └── auth.e2e-spec.ts
```

## The HTTP contract

| Request                                              | Answer                                       |
| ---------------------------------------------------- | -------------------------------------------- |
| `POST /auth/register` with a valid email and password | `201` `{ "id": "<uuid>", "email": "..." }`   |
| `POST /auth/register` with an invalid email           | `400`                                        |
| `POST /auth/register` with a password under 12 chars  | `400`                                        |
| `POST /auth/register` with an email already taken     | `409`                                        |
| `POST /auth/register` or `/login` without strings     | `400`                                        |
| `POST /auth/login` with the right email and password  | `200` `{ "id": "<uuid>", "email": "..." }`   |
| `POST /auth/login` with a wrong password              | `401` `Invalid email or password.`           |
| `POST /auth/login` with an unknown email              | `401` `Invalid email or password.` (same!)   |

Both requests send a JSON body: `{ "email": "...", "password": "..." }`.

## Acceptance criteria

- [ ] Every row of the HTTP contract behaves as written.
- [ ] Emails are stored trimmed and in lowercase: `Ana@Example.com ` and
      `ana@example.com` are the same account.
- [ ] The password is never stored in plain text and never appears in any answer.
- [ ] `src/auth/domain` and `src/auth/application` import nothing from NestJS.
- [ ] Unit tests cover both use cases and the hasher. The e2e test covers the contract.
- [ ] `npm test`, `npm run test:e2e -w apps/api`, `npm run typecheck`, and
      `npm run lint` pass.

---

## Before you start: one rule about imports

The API is an **ES module** project (NestJS 12's default). In ES modules, Node.js needs
the full file name in every relative import, and TypeScript expects the name of the
**compiled** file. So you write `.js` even though the file on disk is `.ts`:

```ts
import { Email } from './email.js'; // the file is email.ts: this is correct
```

If you forget the `.js`, the typecheck fails with an error that mentions "relative
import paths need explicit file extensions". That is all it means.

## Step 0 · Branch

```bash
git switch main
git pull
git switch -c feat/MST-006-register-and-log-in
```

**Why:** every ticket lives on its own branch and reaches `main` through a pull request.
The branch name says the type of change (`feat`) and the ticket.

---

## Step 1 · Domain errors

**File:** `apps/api/src/auth/domain/auth-errors.ts`

**Why this file exists:** when a rule of Misti is broken, the domain must say *which*
rule, in its own words. It cannot answer "400 Bad Request": HTTP is an outside detail
the domain knows nothing about. So it throws its own errors, and later the controller
translates them into HTTP answers.

```ts
export class InvalidEmailError extends Error {
  constructor() {
    super('The email address is not valid.');
    this.name = 'InvalidEmailError';
  }
}

export class WeakPasswordError extends Error {
  constructor(minLength: number, maxLength: number) {
    super(`The password must be between ${minLength} and ${maxLength} characters long.`);
    this.name = 'WeakPasswordError';
  }
}

export class EmailAlreadyTakenError extends Error {
  constructor() {
    super('An account with this email already exists.');
    this.name = 'EmailAlreadyTakenError';
  }
}

export class InvalidCredentialsError extends Error {
  constructor() {
    super('Invalid email or password.');
    this.name = 'InvalidCredentialsError';
  }
}
```

**Block by block**

- `extends Error`: each rule gets its own class, so later code can ask "which error is
  this?" with `instanceof`. Comparing message strings would break the day someone edits
  a message.
- `super('...')`: the message a human reads.
- `this.name = '...'`: the name shown in logs and stack traces. Without it, every error
  would print as a plain `Error`.
- `InvalidCredentialsError` does not say whether the email or the password was wrong.
  That is on purpose: see Step 8.

---

## Step 2 · The `Email` value object

**File:** `apps/api/src/auth/domain/email.ts`

**Why this file exists:** an email is not just any string. It has rules: it has an `@`,
it has no spaces, and `Ana@Example.com` and `ana@example.com` are the same address. A
**value object** holds those rules in one place. If an `Email` exists, it is valid,
because the only way to make one runs the checks.

```ts
import { InvalidEmailError } from './auth-errors.js';

const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const MAX_LENGTH = 254;

export class Email {
  private constructor(readonly value: string) {}

  static create(raw: string): Email {
    const normalized = raw.trim().toLowerCase();
    if (normalized.length > MAX_LENGTH || !EMAIL_PATTERN.test(normalized)) {
      throw new InvalidEmailError();
    }
    return new Email(normalized);
  }

  equals(other: Email): boolean {
    return this.value === other.value;
  }
}
```

**Block by block**

- `EMAIL_PATTERN`: "something without spaces or `@`, then `@`, then something, a dot,
  something". It is deliberately simple: a perfect email regex does not exist, and the
  only real proof that an email works is sending a message to it (a later ticket).
- `MAX_LENGTH = 254`: the longest address that the email standards allow.
- `private constructor`: nobody can write `new Email('garbage')` from outside. The only
  door is `Email.create`, which validates first.
- `readonly value`: once created, an `Email` never changes. Value objects are
  immutable.
- `trim().toLowerCase()`: **normalization**. Without it, `Ana@Example.com` and
  `ana@example.com` could become two accounts for the same person.
- `equals`: value objects are compared by value, not by reference. Two different
  `Email` objects holding the same text are the same email.

---

## Step 3 · The `PlainPassword` value object

**File:** `apps/api/src/auth/domain/plain-password.ts`

**Why this file exists:** the rule "a password has between 12 and 128 characters" is a
rule of Misti, so it lives in the domain, next to the email rules.

```ts
import { WeakPasswordError } from './auth-errors.js';

const MIN_LENGTH = 12;
const MAX_LENGTH = 128;

export class PlainPassword {
  private constructor(readonly value: string) {}

  static create(raw: string): PlainPassword {
    if (raw.length < MIN_LENGTH || raw.length > MAX_LENGTH) {
      throw new WeakPasswordError(MIN_LENGTH, MAX_LENGTH);
    }
    return new PlainPassword(raw);
  }
}
```

**Block by block**

- `MIN_LENGTH = 12`: length protects a password better than forced symbols do.
  `correct-horse-battery` is stronger than `P@ss1!` and easier to remember.
- `MAX_LENGTH = 128`: hashing is deliberately slow and costly (Step 9). Without a
  maximum, someone could send a password of a million characters to wear out the
  server.
- No `trim()` here: spaces are valid characters in a password. Changing what the user
  typed would lock them out.
- The name says **Plain**: this object holds the password before hashing. It lives a
  few milliseconds in memory and is never stored.

---

## Step 4 · The `User` entity

**File:** `apps/api/src/auth/domain/user.ts`

**Why this file exists:** a user is an **entity**: something with an identity (`id`)
that stays the same even if their data changes later. It holds the password **hash**,
never the password.

```ts
import { Email } from './email.js';

export class User {
  constructor(
    readonly id: string,
    readonly email: Email,
    readonly passwordHash: string,
  ) {}
}
```

**Block by block**

- `readonly id: string`: written inside the constructor's parameters, TypeScript
  declares the property and assigns it in one go. That shorthand is called a
  *parameter property*.
- `email: Email`, not `string`: whoever holds a `User` knows its email is already
  valid and normalized. The type carries the guarantee.
- `passwordHash`: the result of hashing, never the password itself.

**Value object or entity?** Two `Email`s with the same text are the same email (value
object). Two users with the same name are still two people: they differ by `id`
(entity).

**Check:**

```bash
npm run typecheck
```

**Commit:** `feat(auth): add user, email and password domain model`

---

## Step 5 · The ports

**Files:** `apps/api/src/auth/application/ports/user-repository.ts` and
`apps/api/src/auth/application/ports/password-hasher.ts`

**Why these files exist:** the use cases need to store users and to hash passwords,
but they must not know *how* (memory? PostgreSQL? scrypt? argon2?). A **port** is the
contract: "I need something that can do this". The adapters (Steps 6 and 9) fulfill it.

```ts
// user-repository.ts
import { Email } from '../../domain/email.js';
import { User } from '../../domain/user.js';

export abstract class UserRepository {
  abstract findByEmail(email: Email): Promise<User | null>;
  abstract add(user: User): Promise<void>;
}
```

```ts
// password-hasher.ts
export abstract class PasswordHasher {
  abstract hash(plain: string): Promise<string>;
  abstract verify(plain: string, hash: string): Promise<boolean>;
}
```

**Block by block**

- `abstract class`, not `interface`: TypeScript **erases** interfaces when it compiles,
  so at run time they do not exist. NestJS needs something that exists at run time to
  know what to inject (Step 11). An abstract class works as a contract **and** as that
  run-time key, and it still has no NestJS code inside.
- `Promise<...>` everywhere: today the repository lives in memory and answers at once,
  but PostgreSQL will answer over the network. If the port is asynchronous from day
  one, the use cases will not change in MST-007.
- `User | null`: "not found" is a normal answer, not an error. The use case decides what
  it means.
- `add`, not `save`: the method inserts a new user. Updating users does not exist yet.
- The ports live in `application/`, next to the use cases that need them. That is what
  the dependency rule means: **the inside declares what it needs, and the outside
  adapts to it**.

---

## Step 6 · The in-memory adapter and a fake hasher

**File:** `apps/api/src/auth/infrastructure/in-memory-user-repository.ts`

**Why this file exists:** it is the first adapter for `UserRepository`. It keeps users
in a `Map` while the API runs, so you can build the whole feature before there is a
database. Tests use it too, because it is fast and starts empty every time.

```ts
import { Injectable } from '@nestjs/common';
import { UserRepository } from '../application/ports/user-repository.js';
import { EmailAlreadyTakenError } from '../domain/auth-errors.js';
import { Email } from '../domain/email.js';
import { User } from '../domain/user.js';

@Injectable()
export class InMemoryUserRepository implements UserRepository {
  private readonly usersByEmail = new Map<string, User>();

  async findByEmail(email: Email): Promise<User | null> {
    return this.usersByEmail.get(email.value) ?? null;
  }

  async add(user: User): Promise<void> {
    if (this.usersByEmail.has(user.email.value)) {
      throw new EmailAlreadyTakenError();
    }
    this.usersByEmail.set(user.email.value, user);
  }
}
```

**Block by block**

- `@Injectable()`: tells NestJS this class can be created and injected. It is allowed
  here because **infrastructure may know the framework**. Only the domain and the
  application may not.
- `implements UserRepository`: the compiler checks that this class keeps the contract
  of the port. Forget `add`, and the typecheck fails.
- `Map<string, User>` keyed by the normalized email: looking a user up by email is
  instant.
- `?? null`: `Map.get` returns `undefined` when the key is missing. The port promised
  `null`, so the adapter translates.
- The duplicate check inside `add`: it plays the role that a `UNIQUE` constraint will
  play in PostgreSQL. It is the **last line of defense**, even when the use case already
  checked (see interview question 5).

**File:** `apps/api/src/auth/application/testing/fake-password-hasher.ts`

**Why this file exists:** the real hasher is slow on purpose (Step 9). Unit tests of the
use cases do not test hashing, they test the *flow*. A fake that "hashes" instantly
keeps them fast and predictable.

```ts
import { PasswordHasher } from '../ports/password-hasher.js';

export class FakePasswordHasher implements PasswordHasher {
  async hash(plain: string): Promise<string> {
    return `hashed:${plain}`;
  }

  async verify(plain: string, hash: string): Promise<boolean> {
    return hash === `hashed:${plain}`;
  }
}
```

**Block by block**

- `hashed:${plain}`: obviously not secure, and it does not need to be. It is only used
  in tests, and the result is still different from the plain password, so a test can
  prove that the use case stored the *hash*.
- It lives in `application/testing/`, never in production wiring.

---

## Step 7 · The `RegisterUser` use case, with its test

**File:** `apps/api/src/auth/application/register-user.ts`

**Why this file exists:** a **use case** is one thing a user can do with Misti, written
as a sequence of steps. It coordinates the domain and the ports, and it does not know
whether it was called from HTTP, a test, or a command line.

```ts
import { randomUUID } from 'node:crypto';
import { EmailAlreadyTakenError } from '../domain/auth-errors.js';
import { Email } from '../domain/email.js';
import { PlainPassword } from '../domain/plain-password.js';
import { User } from '../domain/user.js';
import { PasswordHasher } from './ports/password-hasher.js';
import { UserRepository } from './ports/user-repository.js';

export interface RegisterUserCommand {
  email: string;
  password: string;
}

export interface RegisteredUser {
  id: string;
  email: string;
}

export class RegisterUser {
  constructor(
    private readonly users: UserRepository,
    private readonly hasher: PasswordHasher,
  ) {}

  async execute(command: RegisterUserCommand): Promise<RegisteredUser> {
    const email = Email.create(command.email);
    const password = PlainPassword.create(command.password);

    const existing = await this.users.findByEmail(email);
    if (existing) {
      throw new EmailAlreadyTakenError();
    }

    const passwordHash = await this.hasher.hash(password.value);
    const user = new User(randomUUID(), email, passwordHash);
    await this.users.add(user);

    return { id: user.id, email: user.email.value };
  }
}
```

**Block by block**

- `RegisterUserCommand`: what comes **in**. Plain strings, because whoever calls the use
  case (the controller) only has strings.
- `RegisteredUser`: what goes **out**. Notice what is missing: the hash. The use case
  decides what may leave, so a careless controller cannot leak it.
- The constructor receives **ports** (`UserRepository`, `PasswordHasher`), never
  adapters. The use case cannot tell memory from PostgreSQL, and it does not need to.
- `Email.create` and `PlainPassword.create` first: if the input breaks a rule, the use
  case stops before touching anything else (**fail fast**).
- `findByEmail` before hashing: hashing is expensive, so the cheap check goes first.
- `randomUUID()` from `node:crypto`: the id is created here, not by the database, so
  the user has an identity before it is stored. `node:crypto` is the runtime's standard
  library, not a framework.
- The use case has **no** `@Injectable()`: it stays pure TypeScript. Step 11 shows how
  NestJS builds it anyway.

**File:** `apps/api/src/auth/application/register-user.spec.ts`

```ts
import { EmailAlreadyTakenError, InvalidEmailError, WeakPasswordError } from '../domain/auth-errors.js';
import { Email } from '../domain/email.js';
import { InMemoryUserRepository } from '../infrastructure/in-memory-user-repository.js';
import { RegisterUser } from './register-user.js';
import { FakePasswordHasher } from './testing/fake-password-hasher.js';

describe('RegisterUser', () => {
  let users: InMemoryUserRepository;
  let registerUser: RegisterUser;

  beforeEach(() => {
    users = new InMemoryUserRepository();
    registerUser = new RegisterUser(users, new FakePasswordHasher());
  });

  it('registers a user with a normalized email and a hashed password', async () => {
    const result = await registerUser.execute({
      email: '  Ana@Example.com ',
      password: 'a-long-password',
    });

    expect(result).toEqual({ id: expect.any(String), email: 'ana@example.com' });
    const stored = await users.findByEmail(Email.create('ana@example.com'));
    expect(stored?.passwordHash).not.toBe('a-long-password');
  });

  it('rejects an email that is already registered, in any letter case', async () => {
    await registerUser.execute({ email: 'ana@example.com', password: 'a-long-password' });

    await expect(
      registerUser.execute({ email: 'ANA@example.com', password: 'another-long-password' }),
    ).rejects.toThrow(EmailAlreadyTakenError);
  });

  it('rejects an invalid email', async () => {
    await expect(
      registerUser.execute({ email: 'not-an-email', password: 'a-long-password' }),
    ).rejects.toThrow(InvalidEmailError);
  });

  it('rejects a password shorter than 12 characters', async () => {
    await expect(
      registerUser.execute({ email: 'ana@example.com', password: 'short' }),
    ).rejects.toThrow(WeakPasswordError);
  });
});
```

**Block by block**

- `beforeEach`: every test starts with a new, empty repository. Tests never depend on
  each other's leftovers.
- `expect.any(String)`: the id is random, so the test checks only that there is one.
- `stored?.passwordHash ... not.toBe('a-long-password')`: the most important
  assertion of the file. It proves the plain password is never stored.
- `rejects.toThrow(EmailAlreadyTakenError)`: the test checks the error **class**, not
  its message.
- `describe`, `it`, `expect` have no import: the Vitest config that NestJS generated
  turns on `globals`.
- A test that imports an adapter is fine: a test is the place where you choose which
  real pieces to plug in. Production code inside `application/` never does that.

**Check:**

```bash
npm test -w apps/api -- register-user
```

You should see 4 passing tests.

---

## Step 8 · The `LogIn` use case, with its test

**File:** `apps/api/src/auth/application/log-in.ts`

**Why this file exists:** the second thing a user can do. It finds the user by email and
checks the password against the stored hash.

```ts
import { InvalidCredentialsError, InvalidEmailError } from '../domain/auth-errors.js';
import { Email } from '../domain/email.js';
import { PasswordHasher } from './ports/password-hasher.js';
import { UserRepository } from './ports/user-repository.js';

export interface LogInCommand {
  email: string;
  password: string;
}

export interface LoggedInUser {
  id: string;
  email: string;
}

export class LogIn {
  constructor(
    private readonly users: UserRepository,
    private readonly hasher: PasswordHasher,
  ) {}

  async execute(command: LogInCommand): Promise<LoggedInUser> {
    const email = this.parseEmail(command.email);

    const user = await this.users.findByEmail(email);
    if (!user) {
      throw new InvalidCredentialsError();
    }

    const passwordMatches = await this.hasher.verify(command.password, user.passwordHash);
    if (!passwordMatches) {
      throw new InvalidCredentialsError();
    }

    return { id: user.id, email: user.email.value };
  }

  private parseEmail(raw: string): Email {
    try {
      return Email.create(raw);
    } catch (error) {
      if (error instanceof InvalidEmailError) {
        throw new InvalidCredentialsError();
      }
      throw error;
    }
  }
}
```

**Block by block**

- **The same error** for "no such email" and "wrong password". If the answers were
  different, an attacker could test thousands of emails and learn which ones have an
  account in Misti. That leak is called **user enumeration**.
- `parseEmail`: a malformed email at login is translated into the same
  `InvalidCredentialsError`, for the same reason. `throw error` at the end lets any
  *unexpected* error keep travelling: we only translate the one we expect.
- No `PlainPassword.create` here: the 12-character rule applies when an account is
  created. If the rule changes one day, old users must still be able to log in, and
  the hash comparison simply fails for a wrong password.
- `hasher.verify(...)`: the use case never compares passwords itself. It does not know
  how hashes work, and it should not.

**File:** `apps/api/src/auth/application/log-in.spec.ts`

```ts
import { InvalidCredentialsError } from '../domain/auth-errors.js';
import { InMemoryUserRepository } from '../infrastructure/in-memory-user-repository.js';
import { LogIn } from './log-in.js';
import { RegisterUser } from './register-user.js';
import { FakePasswordHasher } from './testing/fake-password-hasher.js';

describe('LogIn', () => {
  let logIn: LogIn;

  beforeEach(async () => {
    const users = new InMemoryUserRepository();
    const hasher = new FakePasswordHasher();
    await new RegisterUser(users, hasher).execute({
      email: 'ana@example.com',
      password: 'a-long-password',
    });
    logIn = new LogIn(users, hasher);
  });

  it('logs in with the right email, in any letter case, and password', async () => {
    const user = await logIn.execute({ email: 'ANA@example.com', password: 'a-long-password' });

    expect(user).toEqual({ id: expect.any(String), email: 'ana@example.com' });
  });

  it('rejects a wrong password', async () => {
    await expect(
      logIn.execute({ email: 'ana@example.com', password: 'a-wrong-password' }),
    ).rejects.toThrow(InvalidCredentialsError);
  });

  it('rejects an unknown email with the same error as a wrong password', async () => {
    await expect(
      logIn.execute({ email: 'nobody@example.com', password: 'a-long-password' }),
    ).rejects.toThrow(InvalidCredentialsError);
  });

  it('rejects a malformed email with the same error', async () => {
    await expect(
      logIn.execute({ email: 'not-an-email', password: 'a-long-password' }),
    ).rejects.toThrow(InvalidCredentialsError);
  });
});
```

**Block by block**

- The `beforeEach` registers Ana **through the real use case**, not by writing into the
  repository by hand. The test data is created the same way production creates it.
- The last two tests are the rule from this step, written down: three different
  failures, one single error.

**Check:**

```bash
npm test -w apps/api -- log-in
```

**Commit:** `feat(auth): add register and log-in use cases`

---

## Step 9 · The real hasher: scrypt

**File:** `apps/api/src/auth/infrastructure/scrypt-password-hasher.ts`

**Why this file exists:** it fulfills the `PasswordHasher` port with **scrypt**, a
password-hashing algorithm built into Node.js. You need no extra package. It is
*deliberately* slow and memory-hungry. That makes each guess expensive for an attacker
who steals the database.

```ts
import { Injectable } from '@nestjs/common';
import { randomBytes, scrypt, timingSafeEqual } from 'node:crypto';
import { PasswordHasher } from '../application/ports/password-hasher.js';

interface ScryptParams {
  cost: number;
  blockSize: number;
  parallelism: number;
}

const CURRENT_PARAMS: ScryptParams = { cost: 2 ** 17, blockSize: 8, parallelism: 1 };
const KEY_LENGTH = 64;
const SALT_LENGTH = 16;
const MAX_MEMORY = 256 * 1024 * 1024;

function deriveKey(plain: string, salt: Buffer, params: ScryptParams): Promise<Buffer> {
  return new Promise((resolve, reject) => {
    scrypt(
      plain,
      salt,
      KEY_LENGTH,
      { N: params.cost, r: params.blockSize, p: params.parallelism, maxmem: MAX_MEMORY },
      (error, key) => (error ? reject(error) : resolve(key)),
    );
  });
}

@Injectable()
export class ScryptPasswordHasher implements PasswordHasher {
  async hash(plain: string): Promise<string> {
    const salt = randomBytes(SALT_LENGTH);
    const key = await deriveKey(plain, salt, CURRENT_PARAMS);
    return [
      'scrypt',
      CURRENT_PARAMS.cost,
      CURRENT_PARAMS.blockSize,
      CURRENT_PARAMS.parallelism,
      salt.toString('base64'),
      key.toString('base64'),
    ].join('$');
  }

  async verify(plain: string, stored: string): Promise<boolean> {
    const [algorithm, cost, blockSize, parallelism, salt, key] = stored.split('$');
    if (algorithm !== 'scrypt' || !cost || !blockSize || !parallelism || !salt || !key) {
      return false;
    }

    const expected = Buffer.from(key, 'base64');
    const actual = await deriveKey(plain, Buffer.from(salt, 'base64'), {
      cost: Number(cost),
      blockSize: Number(blockSize),
      parallelism: Number(parallelism),
    });
    return actual.length === expected.length && timingSafeEqual(actual, expected);
  }
}
```

**Block by block**

- `cost: 2 ** 17, blockSize: 8, parallelism: 1`: scrypt's `N`, `r`, and `p`. These
  values follow OWASP's
  [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
  Each hash uses about 128 MiB of memory for a fraction of a second. That is nothing for
  one login, and a wall for someone trying billions of guesses.
- `MAX_MEMORY`: Node.js refuses to use more than 32 MiB for scrypt unless you allow it.
  These parameters need about 128 MiB, so the limit is raised to 256 MiB.
- `randomBytes(SALT_LENGTH)`: a **salt**, 16 random bytes, new for every hash. Two
  users with the same password get different hashes, so one cracked hash reveals
  nothing about the other.
- `deriveKey` wraps `scrypt` in a `Promise`. `scrypt` is an old-style callback function,
  and the wrapper lets the rest of the code use `await`. It runs on Node's thread pool,
  so the server keeps answering other requests while it hashes.
- The stored format `scrypt$N$r$p$salt$key`: the hash **carries its own recipe**. If
  you raise the cost next year, old hashes keep working, because `verify` reads the
  parameters from the stored string instead of using today's.
- `verify` returns `false` for anything malformed. A broken hash means "no access", not
  a crash.
- `timingSafeEqual`: a normal `===` stops at the first different byte, so the time it
  takes leaks how much matched. `timingSafeEqual` always takes the same time. It throws
  if the lengths differ, so the length check goes first.

**File:** `apps/api/src/auth/infrastructure/scrypt-password-hasher.spec.ts`

```ts
import { ScryptPasswordHasher } from './scrypt-password-hasher.js';

describe('ScryptPasswordHasher', () => {
  const hasher = new ScryptPasswordHasher();

  it('verifies the password it hashed', async () => {
    const hash = await hasher.hash('a-long-password');

    expect(await hasher.verify('a-long-password', hash)).toBe(true);
  });

  it('rejects a different password', async () => {
    const hash = await hasher.hash('a-long-password');

    expect(await hasher.verify('a-wrong-password', hash)).toBe(false);
  });

  it('gives the same password a different hash every time', async () => {
    const first = await hasher.hash('a-long-password');
    const second = await hasher.hash('a-long-password');

    expect(first).not.toBe(second);
  });

  it('rejects a malformed hash instead of crashing', async () => {
    expect(await hasher.verify('a-long-password', 'not-a-hash')).toBe(false);
  });
});
```

**Block by block**

- The third test proves the salt works: same input, different output.
- The last test proves the "no access, no crash" rule.
- These tests are slower than the others (each hash takes a moment). That is the price
  of testing the real thing, and the reason the use-case tests use the fake.

**Check:**

```bash
npm test -w apps/api -- scrypt
```

---

## Step 10 · The HTTP controller

**File:** `apps/api/src/auth/infrastructure/http/auth.controller.ts`

**Why this file exists:** it is the **input adapter**. It turns an HTTP request into a
use-case call, and the use case's result or error back into an HTTP answer. It holds no
business rules: if you deleted HTTP tomorrow and added a command line, the use cases
would not notice.

```ts
import {
  BadRequestException,
  Body,
  ConflictException,
  Controller,
  HttpCode,
  HttpStatus,
  Post,
  UnauthorizedException,
} from '@nestjs/common';
import { LogIn, type LoggedInUser } from '../../application/log-in.js';
import { RegisterUser, type RegisteredUser } from '../../application/register-user.js';
import {
  EmailAlreadyTakenError,
  InvalidCredentialsError,
  InvalidEmailError,
  WeakPasswordError,
} from '../../domain/auth-errors.js';

interface CredentialsBody {
  email?: unknown;
  password?: unknown;
}

interface Credentials {
  email: string;
  password: string;
}

@Controller('auth')
export class AuthController {
  constructor(
    private readonly registerUser: RegisterUser,
    private readonly logIn: LogIn,
  ) {}

  @Post('register')
  async register(@Body() body: CredentialsBody | undefined): Promise<RegisteredUser> {
    try {
      return await this.registerUser.execute(readCredentials(body));
    } catch (error) {
      throw toHttpError(error);
    }
  }

  @Post('login')
  @HttpCode(HttpStatus.OK)
  async login(@Body() body: CredentialsBody | undefined): Promise<LoggedInUser> {
    try {
      return await this.logIn.execute(readCredentials(body));
    } catch (error) {
      throw toHttpError(error);
    }
  }
}

function readCredentials(body: CredentialsBody | undefined): Credentials {
  const email = body?.email;
  const password = body?.password;
  if (typeof email !== 'string' || typeof password !== 'string') {
    throw new BadRequestException('email and password must be strings.');
  }
  return { email, password };
}

function toHttpError(error: unknown): Error {
  if (error instanceof InvalidEmailError || error instanceof WeakPasswordError) {
    return new BadRequestException(error.message);
  }
  if (error instanceof EmailAlreadyTakenError) {
    return new ConflictException(error.message);
  }
  if (error instanceof InvalidCredentialsError) {
    return new UnauthorizedException(error.message);
  }
  return error instanceof Error ? error : new Error('Unexpected error');
}
```

**Block by block**

- `@Controller('auth')` + `@Post('register')`: together they answer
  `POST /auth/register`.
- The constructor asks for the **use cases**. NestJS injects them (Step 11 tells it
  how).
- `CredentialsBody` types every field as `unknown`: the body comes from the internet,
  and the client can send anything, a number, an object, or nothing at all. Typing it as
  `string` would be a lie the compiler believes.
- `readCredentials`: checks the **shape** (are they strings?) and nothing more. Whether
  the email is *valid* is a domain rule, and the domain already checks it. One rule,
  one place.
- `body?.email`: if the request has no JSON body, `body` is `undefined`, and the `?.`
  avoids a crash. Copying the fields into `email` and `password` first lets TypeScript
  narrow them from `unknown` to `string` after the `typeof` checks.
- `@HttpCode(HttpStatus.OK)`: NestJS answers `201 Created` to every `POST` by default.
  Register creates something, so `201` is right there. Login creates nothing, so it
  answers `200`.
- `toHttpError`: the **translation table** from domain errors to HTTP. This is the only
  place in the code where "invalid email" becomes "400". The last line lets
  unexpected errors through untouched, and NestJS answers them with `500`.
- `try { return await ... }`: the `await` matters. Without it, the `try` would end
  before the use case fails, and the `catch` would never run.

---

## Step 11 · Wiring the module

**File:** `apps/api/src/auth/auth.module.ts`

**Why this file exists:** something has to decide *which* adapter fills *which* port.
That place is called the **composition root**. In NestJS it is the module. This is the
only file you will change in MST-007 to move from memory to PostgreSQL.

```ts
import { Module } from '@nestjs/common';
import { LogIn } from './application/log-in.js';
import { PasswordHasher } from './application/ports/password-hasher.js';
import { UserRepository } from './application/ports/user-repository.js';
import { RegisterUser } from './application/register-user.js';
import { AuthController } from './infrastructure/http/auth.controller.js';
import { InMemoryUserRepository } from './infrastructure/in-memory-user-repository.js';
import { ScryptPasswordHasher } from './infrastructure/scrypt-password-hasher.js';

@Module({
  controllers: [AuthController],
  providers: [
    { provide: UserRepository, useClass: InMemoryUserRepository },
    { provide: PasswordHasher, useClass: ScryptPasswordHasher },
    {
      provide: RegisterUser,
      useFactory: (users: UserRepository, hasher: PasswordHasher) =>
        new RegisterUser(users, hasher),
      inject: [UserRepository, PasswordHasher],
    },
    {
      provide: LogIn,
      useFactory: (users: UserRepository, hasher: PasswordHasher) => new LogIn(users, hasher),
      inject: [UserRepository, PasswordHasher],
    },
  ],
})
export class AuthModule {}
```

**Block by block**

- `{ provide: UserRepository, useClass: InMemoryUserRepository }`: "whoever asks for
  the port `UserRepository` gets an `InMemoryUserRepository`". This is where the
  abstract class from Step 5 works as a run-time key.
- `useFactory` for the use cases: they have no `@Injectable()` (they are pure
  TypeScript), so NestJS cannot build them on its own. The factory tells it how:
  "take these two ports and call `new`".
- `inject: [...]`: the list of what the factory receives, in order.
- NestJS creates **one** instance of each provider by default. Every request shares the
  same `InMemoryUserRepository`, which is why a user you register is still there when
  you log in.

**Edit:** `apps/api/src/app.module.ts`. Add `AuthModule` to the module's `imports`:

```ts
import { AuthModule } from './auth/auth.module.js';

// inside @Module({ ... }):
imports: [AuthModule],
```

If `imports` already has other modules, add `AuthModule` to the list; do not replace
them.

**Check:** start the API (`npm run start:dev -w apps/api`). The log lists the routes it
mapped, and you should see `/auth/register` and `/auth/login`.

**Commit:** `feat(auth): expose register and login over HTTP`

---

## Step 12 · The e2e test

**File:** `apps/api/test/auth.e2e-spec.ts`

**Why this file exists:** the unit tests proved each piece. This test proves the
**contract**: real HTTP requests against the whole app, with the real wiring and the
real hasher. It is the table from "The HTTP contract", turned into code.

```ts
import { INestApplication } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import request from 'supertest';
import { App } from 'supertest/types.js';
import { AppModule } from './../src/app.module.js';

describe('Auth (e2e)', () => {
  let app: INestApplication<App>;
  const ana = { email: 'ana@example.com', password: 'a-long-password' };

  beforeEach(async () => {
    const moduleFixture = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterEach(async () => {
    await app.close();
  });

  it('registers a user and logs in with the same credentials', async () => {
    const registered = await request(app.getHttpServer())
      .post('/auth/register')
      .send(ana)
      .expect(201);
    expect(registered.body).toEqual({ id: expect.any(String), email: 'ana@example.com' });

    await request(app.getHttpServer())
      .post('/auth/login')
      .send(ana)
      .expect(200)
      .expect({ id: registered.body.id, email: 'ana@example.com' });
  });

  it('answers 409 when the email is already registered', async () => {
    await request(app.getHttpServer()).post('/auth/register').send(ana).expect(201);

    await request(app.getHttpServer()).post('/auth/register').send(ana).expect(409);
  });

  it('answers 400 for an invalid email, a short password, or a missing field', async () => {
    const server = app.getHttpServer();

    await request(server)
      .post('/auth/register')
      .send({ email: 'not-an-email', password: 'a-long-password' })
      .expect(400);
    await request(server)
      .post('/auth/register')
      .send({ email: 'ana@example.com', password: 'short' })
      .expect(400);
    await request(server).post('/auth/register').send({ email: 'ana@example.com' }).expect(400);
  });

  it('answers 401 with the same message for a wrong password and an unknown email', async () => {
    await request(app.getHttpServer()).post('/auth/register').send(ana).expect(201);

    const wrongPassword = await request(app.getHttpServer())
      .post('/auth/login')
      .send({ email: ana.email, password: 'a-wrong-password' })
      .expect(401);
    const unknownEmail = await request(app.getHttpServer())
      .post('/auth/login')
      .send({ email: 'nobody@example.com', password: ana.password })
      .expect(401);

    expect(wrongPassword.body.message).toBe('Invalid email or password.');
    expect(unknownEmail.body.message).toBe(wrongPassword.body.message);
  });
});
```

**Block by block**

- `beforeEach` builds a **new app** for every test, so every test gets a new, empty
  in-memory repository.
- `.send(ana)`: supertest sends the object as a JSON body.
- `toEqual({ id: ..., email: ... })` checks the **whole** body: if a `passwordHash`
  ever leaked into the answer, this test would fail.
- The last test checks the user-enumeration rule over HTTP: same status, same message.

**Check:**

```bash
npm run test:e2e -w apps/api
```

---

## Step 13 · Try it by hand

With the API running, in another terminal:

```bash
curl -i -X POST http://localhost:3001/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"Ana@Example.com","password":"a-long-password"}'

curl -i -X POST http://localhost:3001/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@example.com","password":"a-long-password"}'

curl -i -X POST http://localhost:3001/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@example.com","password":"a-wrong-password"}'
```

You should see `201`, then `200`, then `401`. Now restart the API and log in again: `401`.
The in-memory repository forgot everything. That is expected, and it is exactly what
MST-007 fixes.

---

## Step 14 · Close the ticket

1. Run `npm test`, `npm run test:e2e -w apps/api`, `npm run typecheck`, and
   `npm run lint` from the root. All must pass.
2. Check every acceptance criterion at the top of this ticket.
3. Push the branch and open the pull request: `feat(auth): register and log in`.
4. Tell your mentor, fix the review, merge, and log the session in `PROGRESS.md`.

## Known limits (on purpose, for later tickets)

- **Users vanish on restart.** MST-007 stores them in PostgreSQL.
- **Login returns the user, but nothing keeps you logged in.** MST-008 adds sessions.
- **Two registrations of the same email at the same instant:** both can pass the
  `findByEmail` check while the other is still hashing. Today `add` stops the second one.
  In MST-007, a `UNIQUE` constraint in the database will.
- **Login time can reveal whether an email exists:** an unknown email answers faster,
  because no hash is computed. MST-018 (security rules) fixes it, together with rate
  limiting, which this ticket also lacks.

## Out of scope

Sessions and tokens (MST-008), the login page (MST-009), PostgreSQL (MST-007), email
verification, password reset, rate limiting.

## After finishing: interview questions

Answer them out loud, as in an interview.

1. `RegisterUser` depends on `UserRepository`, not on `InMemoryUserRepository`. What
   does that buy you in MST-007?
2. Why is the login error identical for an unknown email and a wrong password?
3. Why scrypt with a salt, and not SHA-256 of the password?
4. Why are the ports abstract classes and not interfaces in this NestJS project?
5. Two requests register the same email at the same instant. Walk through what happens,
   step by step. Who stops the duplicate today, and who will in MST-007?
6. Where does "invalid email" become "HTTP 400", and why only there?
