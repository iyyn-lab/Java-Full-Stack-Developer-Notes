# 📘 Type Conversion and Casting in Java

---

## 1. Recap: Variables Need a Type

Every variable needs:
- a **name**
- a **data type**

You **cannot change a variable's type** later. You can only assign a value that fits that type.

```java
byte b = 127;   // max value a byte can hold is 127
```

Now the question: **can we assign an `int` value to a `byte`?**

```java
int a = 256;
```

---

## 2. Widening vs Narrowing — The Box Analogy

```java
int a = 256;
byte b = 127;

b = a;   // ❌ will NOT work
a = b;   // ✅ works
```

### Why?

| Direction | Name | Result |
|---|---|---|
| `byte` → `int` | **Widening** | ✅ Works automatically |
| `int` → `byte` | **Narrowing** | ❌ Compiler error |

**Box analogy:**

> You can put a **small item** into a **big box** ✅
> You cannot put a **big item** into a **small box** ❌

The compiler says:

> "You are trying to assign an `int` value into a `byte`. At this point you may lose some data."

---

## 3. Implicit Conversion (Automatic)

```java
byte b = 127;
int a = b;              // byte → int : widening, done automatically
System.out.println(a);  // 127
```

Here Java converts automatically — no cast needed.
This is called **implicit conversion** (widening).

---

## 4. Explicit Conversion = Casting

Suppose `a = 12` and you want to store it in a `byte`:

```java
byte b = 127;
int a = 12;

b = a;          // ❌ compiler error: possible lossy conversion
b = (byte) a;   // ✅ works — we are casting explicitly
```

**Definition:**

> Whenever you do the conversion **explicitly** (yourself), it is called **casting**.

---

## 5. Conversion vs Casting

| Term | Meaning | Example |
|---|---|---|
| **Conversion** | Implicit / automatic | `a = b;` (byte → int) |
| **Casting** | Explicit / manual | `int a = (int) f;` |

---

## 6. What Values Can Be Converted?

- ❌ `char` ↔ `boolean` — **not allowed**.
  `boolean` only supports `true` / `false`; `char` supports all characters.
- ✅ `int`, `float`, `double`, `char` — conversions in the numeric family mostly work.

---

## 7. Float → Int (Losing the Decimal Part)

```java
int x = 5.6;   // ❌ error — 5.6 is a double literal (no 'f'), double → int not allowed
```

You must convert explicitly:

```java
float f = 5.6f;
int x = (int) f;
System.out.println(x);   // 5
```

> ⚠️ The decimal part is **cut off** (truncated). `5.6 → 5`.

---

## 8. Out-of-Range Values (Byte)

```java
byte b = 127;
int a = 257;
b = a;   // ❌ error
```

A `byte` has no decimal part. For a bigger number, Java **truncates the bits** — which behaves like a **modulo** operation.

```
257 % 256 = 1   (byte has 256 possible values)
```

> **Note:** The byte range is **−128 to 127** (256 values total). Truncation keeps the low 8 bits, so `257 → 1`, but `128 → −128` (not 128). For `257` the modulo shortcut gives the correct answer.

---

## 9. Examples from VS Code

### Example 1 — Printing a byte

```java
class Hello {
    public static void main(String a[]) {
        byte b = 127;
        System.out.println(b);
    }
}
```

```
PS E:\practise js code> javac Hello.java
PS E:\practise js code> java Hello
127
```

### Example 2 — Assigning 257 directly to byte

```java
byte b = 257;
```

```
Hello.java:5: error: incompatible types: possible lossy conversion from int to byte
        byte b = 257;
                 ^
1 error
```

### Example 3 — Assigning a byte variable to an int (widening)

```java
class Hello {
    public static void main(String args[]) {
        byte b = 127;
        int a = b;
        System.out.println(a);
    }
}
```

Output: `127` ✅

### Example 4 — Assigning an int to a byte (no cast)

```java
byte k = a;
```

```
Hello.java:7: error: incompatible types: possible lossy conversion from int to byte
        byte k = a;
                 ^
1 error
```

### Example 5 — Assigning an int to byte with casting

```java
class Hello {
    public static void main(String args[]) {
        int a = 12;
        byte k = (byte) a;
        System.out.println(k);
    }
}
```

Output: `12`

### Example 6 — Casting an out-of-range value

```java
class Hello {
    public static void main(String args[]) {
        int a = 257;
        byte k = (byte) a;
        System.out.println(k);
    }
}
```

Output: `1`  (truncation / modulo)

### Example 7 — float to int without casting

```java
class Hello {
    public static void main(String args[]) {
        float f = 5.6f;
        int a = f;
        System.out.println(a);
    }
}
```

```
Hello.java:7: error: incompatible types: possible lossy conversion from float to int
        int a = f;
              ^
1 error
error: compilation failed
```

### Example 8 — float to int with casting

```java
class Hello {
    public static void main(String args[]) {
        float f = 5.6f;
        int a = (int) f;
        System.out.println(a);
    }
}
```

Output: `5`

> This is casting on **primitive values**. Later we will do casting with **objects**.

---

## 10. Type Promotion

```java
class Hello {
    public static void main(String args[]) {
        byte a = 10;
        byte b = 30;

        int result = a * b;
        System.out.println(result);
    }
}
```

Output: `300`

**Why `int` and not `byte`?**

> `byte * byte` should give `byte`… but the result (300) is **out of byte range**.
> So Java **promotes** the result to `int`.

**Definition:**

> When a smaller type's result can overflow, Java automatically promotes it to a bigger type — this is called **type promotion**.

---

## 11. Shortcut: Run a Java File Directly

```java
java Hello.java
```

```
PS E:\practise js code> java Hello.java
127
```

- This compiles **and** runs in one step.
- Available from **JDK 11** onward (single-file source-code launch).
- ⚠️ Good for **learning only** — do **not** use this in company/production projects.
- In real projects you should still do `javac` then `java`.

---

## 📌 Summary

| From | To | Automatic? | Result |
|---|---|---|---|
| `byte` | `int` | ✅ Yes (widening) | Value kept |
| `int` | `byte` | ❌ Needs cast | Truncated / modulo-like |
| `float` | `int` | ❌ Needs cast | Decimal part cut |
| `double` | `int` | ❌ Needs cast | Decimal part cut |
| `char` | `boolean` | ❌ Not possible | — |
| `boolean` | anything | ❌ Not possible | — |
| `byte * byte` | `int` | ✅ Auto (promotion) | Promoted to int |