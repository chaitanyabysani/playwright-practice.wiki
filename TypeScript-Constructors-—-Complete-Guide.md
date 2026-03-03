# TypeScript Constructors — Complete Guide

> 🏷️ **Tags:** `TypeScript` `OOP` `Playwright` `Page Object Model` `Interview Prep`
> 👤 **Author:** Self-learning notes

---

## 📌 Table of Contents

- [What is a Constructor?](#what-is-a-constructor)
- [Why Do We Need It?](#why-do-we-need-it)
- [Basic Syntax](#basic-syntax)
- [Type 1 — Default Constructor](#type-1--default-constructor)
- [Type 2 — Parameterized Constructor](#type-2--parameterized-constructor)
- [Type 3 — Default Parameters Constructor](#type-3--default-parameters-constructor)
- [Type 4 — Constructor Overloading](#type-4--constructor-overloading)
- [Type 5 — Parameter Properties Shorthand](#type-5--parameter-properties-shorthand)
- [Type 6 — Access Modifiers in Constructor](#type-6--access-modifiers-in-constructor)
- [Type 7 — Abstract Class Constructor](#type-7--abstract-class-constructor)
- [Type 8 — Private Constructor (Singleton)](#type-8--private-constructor-singleton)
- [super() — Calling the Parent Constructor](#super--calling-the-parent-constructor)
- [Constructors in Playwright POM](#constructors-in-playwright-pom)
- [All Types — Quick Comparison](#all-types--quick-comparison)
- [Interview Questions & Answers](#interview-questions--answers)
- [Key Takeaways](#key-takeaways)

---

## What is a Constructor?

A **constructor** is a special method inside a class that **runs automatically** when you create an object using `new`.

### 🏠 Real-World Analogy

Think of building a house. Before anyone can live in it, you need to:
- Set the **address**
- Set the **number of rooms**
- Choose the **colour**
- Assign an **owner**

A constructor does the same for a class — it sets everything up so the object is **ready to use** the moment it is created.

```
new LoginPage(page)
       │
       ▼
constructor(page) runs automatically
       │
       ├── this.page = page
       ├── this.usernameInput = page.locator(...)
       ├── this.passwordInput = page.locator(...)
       └── this.loginButton   = page.locator(...)
       │
       ▼
Object is ready ✅
```

---

## Why Do We Need It?

| Without Constructor | With Constructor |
|---|---|
| You must manually set every property after creation | Everything is set up automatically on creation |
| Risk of using an object before it's ready | Object is always ready when received |
| Code repeated in every test | Define once, reuse everywhere |
| Hard to maintain | Easy to maintain and scale |

---

## Basic Syntax

```typescript
class ClassName {
  // Step 1: Declare properties
  propertyName: type;

  // Step 2: Constructor sets them up
  constructor(/* parameters */) {
    this.propertyName = value;  // 'this' = the object being created
  }

  // Step 3: Methods use those properties
  someMethod() {
    return this.propertyName;
  }
}

// Usage — constructor runs HERE automatically
const obj = new ClassName();
```

### Key Rules

| Rule | Detail |
|---|---|
| **Name** | Always called `constructor` — no other name |
| **Auto-runs** | Triggered by `new ClassName()`, never called manually |
| **One per class** | Only one constructor implementation allowed |
| **Returns object** | Never write `return` — the new object is returned automatically |

---

## Type 1 — Default Constructor

> No parameters. Values are **hardcoded** as defaults.

```typescript
class Browser {
  name: string;
  isHeadless: boolean;

  constructor() {               // ← no parameters
    this.name       = 'Chromium';
    this.isHeadless = false;
  }
}

const b = new Browser();        // no arguments needed
console.log(b.name);            // Chromium
console.log(b.isHeadless);      // false
```

### 🎭 In Playwright

```typescript
class TestConfig {
  timeout: number;
  retries: number;

  constructor() {
    this.timeout = 30000;   // 30 seconds default
    this.retries = 2;
  }
}

const config = new TestConfig(); // instantly usable, no args needed
```

**✅ Use when:** Every object of that class should start with the same defaults.

---

## Type 2 — Parameterized Constructor

> Parameters are **required**. Values are passed at creation time.
> This is the **most common type** in Playwright projects.

```typescript
class User {
  username: string;
  role: string;

  constructor(username: string, role: string) {  // ← required params
    this.username = username;
    this.role     = role;
  }
}

const admin = new User('Ravi',  'admin');
const guest = new User('Priya', 'viewer');

console.log(admin.username);  // Ravi
console.log(guest.role);      // viewer
```

### 🎭 In Playwright — LoginPage POM

```typescript
import { Page, Locator } from '@playwright/test';

class LoginPage {
  readonly page: Page;
  readonly usernameInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(page: Page) {            // Page object is REQUIRED
    this.page          = page;
    this.usernameInput = page.locator('#username');
    this.passwordInput = page.locator('#password');
    this.loginButton   = page.locator('#loginBtn');
  }

  async login(username: string, password: string) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}

// In test file:
const loginPage = new LoginPage(page);  // constructor runs here
await loginPage.login('admin', 'pass123');
```

**✅ Use when:** Values differ per object and must be provided by the caller.

---

## Type 3 — Default Parameters Constructor

> Parameters are **optional**. If not passed, fallback values are used.

```typescript
class TestEnvironment {
  baseURL:  string;
  browser:  string;
  headless: boolean;

  constructor(
    baseURL:  string  = 'https://staging.myapp.com',  // default
    browser:  string  = 'chromium',                   // default
    headless: boolean = true                           // default
  ) {
    this.baseURL  = baseURL;
    this.browser  = browser;
    this.headless = headless;
  }
}

const env1 = new TestEnvironment();
// baseURL = https://staging.myapp.com, browser = chromium, headless = true

const env2 = new TestEnvironment('https://prod.myapp.com');
// baseURL overridden, rest still use defaults

const env3 = new TestEnvironment('https://dev.myapp.com', 'firefox', false);
// all overridden
```

### Behaviour at a Glance

| Call | baseURL | browser | headless |
|---|---|---|---|
| `new TestEnvironment()` | staging URL | chromium | true |
| `new TestEnvironment('https://prod.com')` | prod URL | chromium | true |
| `new TestEnvironment(..., 'firefox', false)` | custom | firefox | false |

**✅ Use when:** You want sensible defaults but allow callers to override when needed.

---

## Type 4 — Constructor Overloading

> Multiple **signatures**, one **implementation body**.
> TypeScript does NOT support multiple constructor bodies like Java/C# — all cases are handled with `if/else` inside a single body.

```typescript
class TestData {
  username: string;
  password: string;
  role:     string;

  // Signature 1 — individual strings
  constructor(username: string, password: string, role: string);

  // Signature 2 — single object
  constructor(data: { username: string; password: string; role: string });

  // ONE implementation handles BOTH
  constructor(
    usernameOrData: string | { username: string; password: string; role: string },
    password?: string,
    role?:     string
  ) {
    if (typeof usernameOrData === 'object') {
      this.username = usernameOrData.username;
      this.password = usernameOrData.password;
      this.role     = usernameOrData.role;
    } else {
      this.username = usernameOrData;
      this.password = password!;
      this.role     = role!;
    }
  }
}

// Both of these work!
const u1 = new TestData('Ravi', 'pass123', 'admin');
const u2 = new TestData({ username: 'Priya', password: 'pass456', role: 'viewer' });
```

**✅ Use when:** The same class needs to be created in multiple different ways.

---

## Type 5 — Parameter Properties Shorthand

> **TypeScript-exclusive** feature. Declare and initialise properties in **one step** by adding an access modifier inside the constructor parameters.

### ❌ Long Way

```typescript
class LoginPage {
  readonly page: Page;
  readonly url: string;

  constructor(page: Page, url: string) {
    this.page = page;   // manual assignment
    this.url  = url;    // manual assignment
  }
}
```

### ✅ Short Way (Parameter Properties)

```typescript
class LoginPage {
  // No separate property declarations needed!
  constructor(
    readonly page: Page,
    readonly url: string
  ) {}  // TypeScript handles assignment automatically
}
```

### 🎭 In Playwright — Modern POM Pattern

```typescript
class CheckoutPage {
  constructor(
    private readonly page: Page,
    private readonly baseURL: string = 'https://myapp.com'
  ) {}

  async navigate() {
    await this.page.goto(this.baseURL + '/checkout');  // directly usable ✅
  }
}
```

**✅ Use when:** You want clean, concise class definitions — preferred in modern Playwright projects.

---

## Type 6 — Access Modifiers in Constructor

> Control **who can read or change** each property.

```typescript
class UserAccount {
  constructor(
    public    username: string,   // ✅ accessible EVERYWHERE
    private   password: string,   // 🔒 only INSIDE this class
    protected role:     string,   // 🔐 this class + child classes only
    readonly  id:       number    // 📌 set once, NEVER reassigned
  ) {}

  showPassword() {
    return this.password;  // ✅ works inside class
  }
}

const user = new UserAccount('Ravi', 'secret', 'admin', 101);

console.log(user.username);  // ✅ Ravi
console.log(user.password);  // ❌ Error — private
console.log(user.role);      // ❌ Error — protected
console.log(user.id);        // ✅ 101

user.id = 999;               // ❌ Error — readonly, cannot reassign
```

### Access Modifiers Summary

| Modifier | Same Class | Child Class | Outside Class | Can Reassign? |
|---|---|---|---|---|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `private` | ✅ | ❌ | ❌ | ✅ (inside) |
| `protected` | ✅ | ✅ | ❌ | ✅ (inside) |
| `readonly` | ✅ | ✅ | ✅ | ❌ Never |

**✅ Use when:** You need to protect sensitive properties or prevent accidental reassignment.

---

## Type 7 — Abstract Class Constructor

> An abstract class **cannot be instantiated directly** — it can only be extended. Its constructor sets up shared properties for all child classes.

```typescript
abstract class BasePage {
  constructor(protected readonly page: Page) {}

  // Child classes MUST implement this
  abstract navigate(): Promise<void>;

  // Shared methods available to ALL child pages
  async takeScreenshot(name: string) {
    await this.page.screenshot({ path: `./screenshots/${name}.png` });
  }

  async getTitle(): Promise<string> {
    return this.page.title();
  }
}

// ❌ Cannot do this:
const base = new BasePage(page);   // Error — abstract class!

// ✅ Must extend:
class LoginPage extends BasePage {
  constructor(page: Page) {
    super(page);                   // runs BasePage constructor first
  }

  async navigate() {
    await this.page.goto('/login');
  }
}

class DashboardPage extends BasePage {
  constructor(page: Page) {
    super(page);
  }

  async navigate() {
    await this.page.goto('/dashboard');
  }
}
```

### Inheritance Structure

```
              BasePage (abstract)
              constructor(page)
              abstract navigate()
              takeScreenshot()
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   LoginPage   DashboardPage  CartPage
   super(page) super(page)    super(page)
   navigate()  navigate()     navigate()
```

**✅ Use when:** You want a common base for all page classes and want to enforce that every page implements certain methods.

---

## Type 8 — Private Constructor (Singleton)

> A **private constructor** prevents `new ClassName()` from being used outside the class. A static `getInstance()` method always returns the **same single object**.

```typescript
class PlaywrightConfig {
  private static instance: PlaywrightConfig;  // holds the ONE object
  private baseURL: string;
  private timeout: number;

  private constructor() {                     // ← private: blocks new
    this.baseURL = process.env.BASE_URL  || 'https://myapp.com';
    this.timeout = Number(process.env.TIMEOUT) || 30000;
  }

  static getInstance(): PlaywrightConfig {
    if (!PlaywrightConfig.instance) {
      PlaywrightConfig.instance = new PlaywrightConfig(); // created only once
    }
    return PlaywrightConfig.instance;          // always the same object
  }

  getBaseURL() { return this.baseURL; }
  getTimeout() { return this.timeout; }
}

// ❌ Error — constructor is private
const c = new PlaywrightConfig();

// ✅ Correct — always the same instance
const cfg1 = PlaywrightConfig.getInstance();
const cfg2 = PlaywrightConfig.getInstance();

console.log(cfg1 === cfg2);  // true — same object!
```

### How Singleton Works

```
Test A → getInstance() ─┐
Test B → getInstance() ──┼──→ Same ONE instance of PlaywrightConfig
Test C → getInstance() ─┘
```

**✅ Use when:** You need one shared config/connection object across all tests — avoids duplicate instances and conflicting state.

---

## super() — Calling the Parent Constructor

When a class **extends** another class, the child constructor **must** call `super()` before using `this`. It runs the parent constructor first.

> ⚠️ **Golden Rule:** `super()` must always be the **first line** inside a child constructor.

```typescript
class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
    console.log('Animal constructor ran');
  }
}

class Dog extends Animal {
  breed: string;

  constructor(name: string, breed: string) {
    super(name);           // ← MUST be first — runs Animal constructor
    this.breed = breed;    // ← only after super() can we use this
    console.log('Dog constructor ran');
  }
}

const dog = new Dog('Buddy', 'Labrador');
// Console: Animal constructor ran
// Console: Dog constructor ran

console.log(dog.name);   // Buddy  ← from Animal
console.log(dog.breed);  // Labrador ← from Dog
```

### 🎭 In Playwright — BasePage Chain

```typescript
abstract class BasePage {
  constructor(protected readonly page: Page) {
    console.log('BasePage ready');
  }

  async waitForLoad() {
    await this.page.waitForLoadState('networkidle');
  }
}

class LoginPage extends BasePage {
  readonly loginBtn: Locator;

  constructor(page: Page) {
    super(page);                                   // BasePage runs first ✅
    this.loginBtn = page.locator('#loginBtn');     // then LoginPage setup
  }
}
```

---

## Constructors in Playwright POM

Here is a complete, **production-ready** Page Object Model using all constructor concepts.

### BasePage.ts

```typescript
import { Page } from '@playwright/test';

export abstract class BasePage {
  // Type 5: Parameter Properties Shorthand
  // Type 6: protected + readonly access modifiers
  constructor(protected readonly page: Page) {}

  // Type 7: Abstract — every child page MUST implement this
  abstract navigate(): Promise<void>;

  async takeScreenshot(name: string) {
    await this.page.screenshot({ path: `./screenshots/${name}.png` });
  }

  async getTitle(): Promise<string> {
    return this.page.title();
  }
}
```

### LoginPage.ts

```typescript
import { Page, Locator } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  private readonly usernameInput: Locator;
  private readonly passwordInput: Locator;
  private readonly loginButton:   Locator;
  private readonly errorMessage:  Locator;

  constructor(page: Page) {
    super(page);                                         // Type 7 + super()
    this.usernameInput = page.locator('#username');
    this.passwordInput = page.locator('#password');
    this.loginButton   = page.locator('#loginBtn');
    this.errorMessage  = page.locator('.error-msg');
  }

  async navigate() {
    await this.page.goto('/login');
  }

  async login(username: string, password: string) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }

  async getErrorMessage(): Promise<string | null> {
    return this.errorMessage.textContent();
  }
}
```

### config/PlaywrightConfig.ts

```typescript
export class PlaywrightConfig {
  private static instance: PlaywrightConfig;   // Type 8: Singleton

  private constructor(                          // Type 8: private constructor
    private readonly baseURL: string,
    private readonly timeout: number
  ) {}

  static getInstance(): PlaywrightConfig {
    if (!PlaywrightConfig.instance) {
      PlaywrightConfig.instance = new PlaywrightConfig(
        process.env.BASE_URL  || 'https://myapp.com',
        Number(process.env.TIMEOUT) || 30000
      );
    }
    return PlaywrightConfig.instance;
  }

  getBaseURL() { return this.baseURL; }
  getTimeout() { return this.timeout; }
}
```

### login.spec.ts

```typescript
import { test, expect }  from '@playwright/test';
import { LoginPage }     from './pages/LoginPage';
import { PlaywrightConfig } from './config/PlaywrightConfig';

const config = PlaywrightConfig.getInstance();

test('valid login', async ({ page }) => {
  const loginPage = new LoginPage(page);   // Type 2: Parameterized

  await loginPage.navigate();
  await loginPage.login('admin', 'pass123');
  await expect(page).toHaveURL('/dashboard');
});

test('invalid login shows error', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.navigate();
  await loginPage.login('wrong', 'wrong');

  const error = await loginPage.getErrorMessage();
  expect(error).toBe('Invalid credentials');
});
```

---

## All Types — Quick Comparison

| # | Type | Syntax | Best Used When | Playwright Use Case |
|---|---|---|---|---|
| 1 | Default | `constructor() {}` | All objects share same defaults | `TestConfig` with default timeout/retries |
| 2 | Parameterized | `constructor(x: T) {}` | Values differ per object | POM page classes with `page: Page` |
| 3 | Default Params | `constructor(x = val) {}` | Optional config overrides | `ApiHelper` with optional base URL |
| 4 | Overloading | Multiple signatures + one body | Multiple creation styles needed | `PageFactory` flexible initialisation |
| 5 | Param Properties | `constructor(private x: T) {}` | Shorthand, clean code | Modern POM with concise syntax |
| 6 | Access Modifiers | `public/private/protected/readonly` | Encapsulation and data protection | All locators marked `private readonly` |
| 7 | Abstract Class | `abstract class + super()` | Shared base for all page classes | `BasePage` enforcing `navigate()` |
| 8 | Private Singleton | `private constructor + getInstance()` | One shared instance across tests | `PlaywrightConfig` / `DBConnection` |

---

## Interview Questions & Answers

<details>
<summary><b>Q1: What is a constructor in TypeScript?</b></summary>

A constructor is a special method inside a class that runs automatically when you create an object using `new`. Its job is to initialise (set up) all the properties of the object so it is ready to use.

</details>

<details>
<summary><b>Q2: How many types of constructors are there in TypeScript?</b></summary>

There are **8 types**: Default, Parameterized, Default Parameters, Overloading, Parameter Properties Shorthand, Access Modifiers, Abstract Class Constructor, and Private Constructor (Singleton).

</details>

<details>
<summary><b>Q3: Can a TypeScript class have multiple constructors?</b></summary>

No. TypeScript allows only **one constructor implementation**. However, you can define multiple signatures (constructor overloading) that all funnel into a single implementation body using `if/else` logic.

</details>

<details>
<summary><b>Q4: What is super() and why is it needed?</b></summary>

`super()` calls the **parent class constructor**. When a class extends another class, `super()` must be the first line in the child constructor before using `this`. Without it, TypeScript throws a compile error.

</details>

<details>
<summary><b>Q5: Which constructor type is most used in Playwright?</b></summary>

The **Parameterized Constructor** — specifically passing `page: Page` in the Page Object Model to initialise the page object and all locators. Combined with Parameter Properties Shorthand for cleaner syntax.

</details>

<details>
<summary><b>Q6: What is the difference between private and protected?</b></summary>

- `private` — accessible **only inside the same class**
- `protected` — accessible inside the same class **AND any class that extends it**

</details>

<details>
<summary><b>Q7: What is readonly and when would you use it?</b></summary>

`readonly` allows a property to be set only **once** during construction and prevents any reassignment afterwards. In Playwright POM, all locators are marked `readonly` to prevent accidental changes during test execution.

</details>

<details>
<summary><b>Q8: What is the Singleton pattern and why use it?</b></summary>

The Singleton pattern uses a **private constructor** + static `getInstance()` method to ensure only **one instance** of a class ever exists. Useful for shared config, database connections, or any resource that should not be duplicated across tests.

</details>

<details>
<summary><b>Q9: What is an abstract class constructor used for?</b></summary>

It defines shared setup code in a base class that **cannot be instantiated directly**. All child classes must extend it and implement any abstract methods. In Playwright, `BasePage` is a classic example — it holds the `page` object and shared utility methods.

</details>

<details>
<summary><b>Q10: What is Parameter Properties Shorthand?</b></summary>

A TypeScript-exclusive feature where adding an access modifier (`public`, `private`, `protected`, or `readonly`) in the constructor parameter automatically **declares and assigns** the property. Eliminates the need to write separate declarations and `this.x = x` assignments.

</details>

---

## Key Takeaways

```
CONSTRUCTORS IN TYPESCRIPT — MENTAL MAP
│
├── 1. Default               → constructor() {}
├── 2. Parameterized         → constructor(page: Page) {}          ← Most used in Playwright
├── 3. Default Parameters    → constructor(url = 'https://...') {}
├── 4. Overloading           → multiple signatures, one body
├── 5. Param Properties      → constructor(private readonly page: Page) {}
├── 6. Access Modifiers      → public / private / protected / readonly
├── 7. Abstract Class        → abstract class Base { constructor() {} }
└── 8. Private Constructor   → private constructor() {}            ← Singleton pattern
```

### 💬 One-Liner for Interviews

> *"In TypeScript, constructors come in 8 forms — Default, Parameterized, Default Parameters, Overloading, Parameter Properties Shorthand, Access Modifiers, Abstract Class Constructor, and Private Constructor for Singleton. In Playwright POM, we use Parameterized constructors with `readonly` access modifiers and shorthand Parameter Properties to cleanly initialise the page object and locators. The Abstract BasePage pattern enforces consistency across all page classes, and the Singleton pattern is ideal for shared configuration objects."*

---

## References

- [TypeScript Official Docs — Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html)
- [Playwright Docs — Page Object Model](https://playwright.dev/docs/pom)
- [TypeScript Deep Dive — Classes](https://basarat.gitbook.io/typescript/future-javascript/classes)

---

*📝 Notes compiled from self-learning. Updated as knowledge grows.*
