# Java Localization – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

Localization (often abbreviated as **l10n**) is Java's built-in mechanism for making applications behave correctly across different languages, countries, and cultural conventions — without changing the core application logic.

Without localization, a developer would need to hard-code every regional difference: date formats, number separators, currency symbols, translated UI strings, and more. Java's localization APIs remove this burden by providing a set of classes that automatically adapt to a given region at runtime.

### Where it fits in the bigger picture

Localization sits inside Java's broader **internationalization (i18n)** support. The key distinction:

- **Internationalization** — designing the application so it *can* support multiple locales (using `Locale`, `ResourceBundle`, `NumberFormat`, etc.)
- **Localization** — providing the actual locale-specific data (`.properties` files, translated strings, regional formatting rules)

Localization is tested on the **OCP Java exam** and is directly relevant to any real-world application that serves users in more than one country or language.

---

## 2. Sub-topics

---

### 2.1 Locales

#### Concept Explained

A `Locale` object in Java represents a specific geographical, political, or cultural region. It encodes three pieces of information:

- **Language** — a lowercase ISO 639 code (e.g. `"en"`, `"fr"`, `"de"`)
- **Country** — an uppercase ISO 3166 code (e.g. `"US"`, `"FR"`, `"DE"`)
- **Variant** — optional, rarely used in practice

`Locale` objects themselves do not format anything — they are passed *into* formatting classes (like `NumberFormat` or `DateTimeFormatter`) to tell those classes which regional rules to apply.

#### Syntax Rules

- Language codes must always be **lowercase** (`"en"`, `"fr"`)
- Country codes must always be **uppercase** (`"US"`, `"FR"`)
- `new Locale(language, country)` is the legacy constructor — deprecated from Java 19+
- `Locale.of(language, country)` is the preferred factory method from Java 19+
- `Locale.Builder` is the most flexible option and is not deprecated
- Built-in constants like `Locale.US`, `Locale.FRANCE`, `Locale.GERMANY`, `Locale.JAPAN` are always available
- `Locale.getDefault()` returns the JVM's locale, which is typically derived from the OS settings
- Providing wrong-case codes does **not** throw an exception — it silently creates an invalid/unrecognised locale

#### Code Example (Working)

```java
import java.util.Locale;

public class LocaleDemo {
    public static void main(String[] args) {

        // 1. Using a built-in constant
        Locale us = Locale.US;                        // language=en, country=US

        // 2. Using the constructor (language, country) — deprecated Java 19+
        Locale france = new Locale("fr", "FR");

        // 3. Using Locale.of() — preferred from Java 19+
        Locale germany = Locale.of("de", "DE");

        // 4. Using Locale.Builder — most flexible
        Locale japan = new Locale.Builder()
                            .setLanguage("ja")
                            .setRegion("JP")
                            .build();

        // 5. Getting the system default locale
        Locale defaultLocale = Locale.getDefault();

        System.out.println(us.getLanguage());                    // en
        System.out.println(us.getCountry());                     // US
        System.out.println(us.getDisplayName());                 // English (United States)
        System.out.println(france.getDisplayName(Locale.FRENCH)); // français (France)
        System.out.println(defaultLocale);                       // e.g. en_IN
    }
}
```

#### Code Example (Broken)

```java
import java.util.Locale;

public class BrokenLocale {
    public static void main(String[] args) {
        Locale loc = new Locale("EN", "us");  // ❌ Wrong case
        System.out.println(loc.getDisplayName());
        // Prints nothing useful — returns empty or unrecognised locale
    }
}
```

**Error produced:** No exception is thrown. Java silently creates an invalid locale. `getDisplayName()` returns an empty or unrecognised string.

**Why:** Language codes must be lowercase (`"en"`), and country codes must be uppercase (`"US"`). This rule follows the BCP 47 standard. Java does not validate these at construction time, making this a silent bug.

#### Key Takeaways

- `Locale` itself does not format anything — it is a parameter passed to formatting classes.
- Language = lowercase, Country = uppercase. Always. No exceptions.
- Wrong case does not throw an exception — it silently produces an invalid locale.
- `Locale.of()` is the preferred construction method from Java 19+; `new Locale()` is deprecated.

#### MCQ Review

**Q1. Which of the following correctly creates a Locale for French as spoken in Canada?**

- A) `new Locale("FR", "ca")` — ❌ Both cases are wrong: language must be lowercase, country uppercase.
- B) `Locale.of("fr", "CA")` — ✅ Correct. Language lowercase, country uppercase.
- C) `Locale.of("FR", "CA")` — ❌ Language must be lowercase `"fr"`.
- D) `new Locale("fr", "canada")` — ❌ Country code must be the ISO two-letter uppercase code `"CA"`, not the full name.

**Correct: B**

---

**Q2. What does `Locale.getDefault()` return?**

- A) Always `Locale.US` — ❌ It does not default to US unless the JVM is configured that way.
- B) The locale set in the JVM, typically based on the operating system's regional settings — ✅ Correct.
- C) The locale of the last `Locale` object created — ❌ `getDefault()` is not affected by object creation.
- D) It throws an exception if no locale is explicitly set — ❌ It always returns a value; a fallback is always available.

**Correct: B**

---

**Q3. You call `locale.getLanguage()` on `Locale.FRANCE`. What does it return?**

- A) `"FRENCH"` — ❌ `getLanguage()` never returns the full language name.
- B) `"France"` — ❌ That is the country name, not the language code.
- C) `"fr"` — ✅ Correct. `getLanguage()` always returns the lowercase ISO language code.
- D) `"FR"` — ❌ `"FR"` is the country code returned by `getCountry()`, not `getLanguage()`.

**Correct: C**

---

### 2.2 Resource Bundles

#### Concept Explained

A `ResourceBundle` is a mechanism for storing locale-sensitive strings and data **outside** Java source code — in `.properties` files. Each file contains key-value pairs for a specific locale. At runtime, Java automatically loads the most appropriate file based on the active `Locale`.

This separation of text from logic is what enables an application to be translated without modifying any Java code.

#### Syntax Rules

**File naming convention — must be followed exactly:**

```
baseName.properties                    ← default (fallback)
baseName_language.properties           ← language only
baseName_language_country.properties   ← language + country (most specific)
```

- The base name is **case-sensitive** on Linux/macOS
- Files must be on the **classpath** to be found by `ResourceBundle.getBundle()`
- `.properties` files store plain `key=value` pairs
- Java searches for a match using a **fallback chain**, stopping at the first match
- If no file is found at any level, Java throws `MissingResourceException`

**Fallback chain for `fr_FR`:**
```
baseName_fr_FR.properties   ← most specific (checked first)
baseName_fr.properties       ← language only
baseName.properties          ← default (checked last)
```

#### Code Example (Working)

**Step 1 — Create `.properties` files:**

```properties
# messages.properties  (default/fallback)
greeting=Hello
farewell=Goodbye
```

```properties
# messages_fr_FR.properties
greeting=Bonjour
farewell=Au revoir
```

```properties
# messages_de_DE.properties
greeting=Hallo
farewell=Auf Wiedersehen
```

**Step 2 — Load and use in Java:**

```java
import java.util.Locale;
import java.util.ResourceBundle;

public class ResourceBundleDemo {
    public static void main(String[] args) {

        // Load for French (France)
        Locale localeFR = Locale.of("fr", "FR");
        ResourceBundle bundleFR = ResourceBundle.getBundle("messages", localeFR);
        System.out.println(bundleFR.getString("greeting")); // Bonjour

        // Load for German (Germany)
        Locale localeDE = Locale.of("de", "DE");
        ResourceBundle bundleDE = ResourceBundle.getBundle("messages", localeDE);
        System.out.println(bundleDE.getString("farewell")); // Auf Wiedersehen

        // Load for a locale with no matching file — falls back to default
        Locale localeJP = Locale.of("ja", "JP");
        ResourceBundle bundleJP = ResourceBundle.getBundle("messages", localeJP);
        System.out.println(bundleJP.getString("greeting")); // Hello  ← fallback
    }
}
```

#### Code Example (Broken)

```java
import java.util.Locale;
import java.util.ResourceBundle;

public class BrokenBundle {
    public static void main(String[] args) {
        Locale locale = Locale.of("fr", "FR");
        ResourceBundle bundle = ResourceBundle.getBundle("Messages", locale); // ❌
        System.out.println(bundle.getString("greeting"));
    }
}
```

**Error produced:** `java.util.MissingResourceException: Can't find bundle for base name Messages, locale fr_FR`

**Why:** The base name `"Messages"` (capital M) does not match the file `messages.properties` (lowercase m). File names are case-sensitive on Linux/macOS. Additionally, if the `.properties` file is not on the classpath, the same exception is thrown even if the file physically exists elsewhere.

#### Key Takeaways

- `.properties` file names are case-sensitive on Linux/macOS — match the base name exactly.
- Always provide a default `baseName.properties` file as a fallback. Without it, unmatched locales throw `MissingResourceException`.
- Java uses a three-step fallback chain: `language_country` → `language` → `default`.
- Files must be on the classpath, not just in the file system.

#### MCQ Review

**Q1. You have `messages.properties` and `messages_fr.properties` but no `messages_fr_FR.properties`. What does Java load when the locale is `fr_FR`?**

- A) Throws `MissingResourceException` immediately — ❌ Java does not give up until the entire fallback chain is exhausted.
- B) `messages.properties` (the default) — ❌ Java finds a partial match before reaching the default.
- C) `messages_fr.properties` (partial match) — ✅ Correct. The fallback chain finds `messages_fr.properties` before the default.
- D) An empty bundle — ❌ Java does not return empty bundles; it either finds a file or throws an exception.

**Correct: C**

---

**Q2. Which exception does Java throw when no matching `ResourceBundle` is found at any level of the fallback chain?**

- A) `FileNotFoundException` — ❌ This is for file I/O, not resource bundle loading.
- B) `LocaleNotFoundException` — ❌ This class does not exist in Java.
- C) `MissingResourceException` — ✅ Correct. This is an unchecked runtime exception thrown when no bundle is found.
- D) `NullPointerException` — ❌ Not thrown in this scenario.

**Correct: C**

---

**Q3. What is the correct file name for a resource bundle with base name `labels`, targeting Spanish spoken in Mexico?**

- A) `labels_MX_es.properties` — ❌ Order is wrong; language always comes before country.
- B) `labels_ES_MX.properties` — ❌ Language code must be lowercase: `es`, not `ES`.
- C) `labels_es_MX.properties` — ✅ Correct. Language lowercase, country uppercase, language before country.
- D) `labels_spanish_mexico.properties` — ❌ Must use ISO codes, not full names.

**Correct: C**

---

### 2.3 Formatting — Dates

#### Concept Explained

Date formatting in Java is locale-sensitive: the same `LocalDate` or `Date` object will be displayed in different formats depending on the user's region. Java provides two APIs for this:

- **Legacy API** (`DateFormat` / `SimpleDateFormat`) — available since Java 1.1, still tested on the OCP exam, **not thread-safe**
- **Modern API** (`DateTimeFormatter`) — introduced in Java 8, **thread-safe, immutable, and preferred**

Both APIs support style-based formatting (SHORT, MEDIUM, LONG, FULL) which automatically applies locale-appropriate patterns.

#### Syntax Rules

**Legacy API (`DateFormat`):**
- `DateFormat.getDateInstance(style, locale)` — date-only formatter
- `DateFormat.getTimeInstance(style, locale)` — time-only formatter
- `DateFormat.getDateTimeInstance(dateStyle, timeStyle, locale)` — combined
- Styles: `DateFormat.SHORT`, `DateFormat.MEDIUM`, `DateFormat.LONG`, `DateFormat.FULL`
- `.format(Date)` converts a `Date` to a `String`
- `.parse(String)` converts a `String` to a `Date` — throws checked `ParseException`
- **Not thread-safe** — do not share instances across threads

**Modern API (`DateTimeFormatter`):**
- `DateTimeFormatter.ofLocalizedDate(FormatStyle)` — locale-sensitive, requires `.withLocale(locale)`
- `DateTimeFormatter.ofPattern("dd/MM/yyyy")` — custom pattern, **not locale-sensitive**
- `date.format(formatter)` — `LocalDate` → `String`
- `LocalDate.parse(string, formatter)` — `String` → `LocalDate`
- `LocalDate.parse(string)` with no formatter — expects ISO-8601 (`yyyy-MM-dd`) only
- `DateTimeFormatter` instances are immutable and thread-safe

**`FormatStyle` values:**

| Style | US Example |
|---|---|
| `SHORT` | `4/25/26` |
| `MEDIUM` | `Apr 25, 2026` |
| `LONG` | `April 25, 2026` |
| `FULL` | `Saturday, April 25, 2026` |

#### Code Example (Working)

**Legacy API:**

```java
import java.text.DateFormat;
import java.util.Date;
import java.util.Locale;

public class LegacyDateFormat {
    public static void main(String[] args) {

        Date today = new Date(); // current date/time

        // getDateInstance(style, locale)
        DateFormat shortUS = DateFormat.getDateInstance(DateFormat.SHORT, Locale.US);
        DateFormat fullDE  = DateFormat.getDateInstance(DateFormat.FULL, Locale.GERMANY);
        DateFormat mediumFR = DateFormat.getDateInstance(DateFormat.MEDIUM, Locale.FRANCE);

        System.out.println(shortUS.format(today));   // 4/25/26
        System.out.println(fullDE.format(today));    // Samstag, 25. April 2026
        System.out.println(mediumFR.format(today));  // 25 avr. 2026
    }
}
```

**Modern API:**

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.Locale;

public class ModernDateFormat {
    public static void main(String[] args) {

        LocalDate date = LocalDate.of(2026, 4, 25);

        // ofLocalizedDate(style) — locale-sensitive
        DateTimeFormatter usFormatter = DateTimeFormatter
                .ofLocalizedDate(FormatStyle.SHORT)
                .withLocale(Locale.US);

        DateTimeFormatter jpFormatter = DateTimeFormatter
                .ofLocalizedDate(FormatStyle.FULL)
                .withLocale(Locale.JAPAN);

        System.out.println(date.format(usFormatter)); // 4/25/26
        System.out.println(date.format(jpFormatter)); // 2026年4月25日土曜日

        // Custom pattern (NOT locale-sensitive — same everywhere)
        DateTimeFormatter custom = DateTimeFormatter.ofPattern("dd-MM-yyyy");
        System.out.println(date.format(custom));      // 25-04-2026
    }
}
```

**Parsing:**

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class ParseDemo {
    public static void main(String[] args) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");

        // format: LocalDate → String
        String formatted = LocalDate.of(2026, 4, 25).format(formatter);
        System.out.println(formatted); // 25/04/2026

        // parse: String → LocalDate
        LocalDate parsed = LocalDate.parse("25/04/2026", formatter);
        System.out.println(parsed);    // 2026-04-25
    }
}
```

#### Code Example (Broken)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class BrokenDateFormat {
    public static void main(String[] args) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        LocalDate date = LocalDate.parse("25/04/2026"); // ❌ No formatter passed
        System.out.println(date);
    }
}
```

**Error produced:** `java.time.format.DateTimeParseException: Text '25/04/2026' could not be parsed at index 0`

**Why:** `LocalDate.parse(String)` with no formatter expects the ISO-8601 format `yyyy-MM-dd`. The string `"25/04/2026"` does not match, so parsing fails. Fix: `LocalDate.parse("25/04/2026", formatter)`.

#### Key Takeaways

- `LocalDate.parse(String)` with no formatter **requires ISO-8601 (`yyyy-MM-dd`)** — any other format needs an explicit formatter.
- `DateTimeFormatter.ofPattern()` produces **the same output regardless of locale**. Use `ofLocalizedDate()` + `withLocale()` for true locale-sensitive output.
- `DateFormat` (legacy) is **not thread-safe** — never share a single instance across threads.
- `DateTimeFormatter` (modern) is **thread-safe and immutable** — safe to share.

#### MCQ Review

**Q1. Which `DateFormat` style produces the most detailed output, including the day of the week?**

- A) `DateFormat.LONG` — ❌ LONG includes the full month name but not the day of the week.
- B) `DateFormat.MEDIUM` — ❌ MEDIUM is a mid-level format, e.g. `Apr 25, 2026`.
- C) `DateFormat.FULL` — ✅ Correct. FULL is the most verbose style and includes the day of the week.
- D) `DateFormat.SHORT` — ❌ SHORT is the most abbreviated format, e.g. `4/25/26`.

**Correct: C**

---

**Q2. What is the default format expected by `LocalDate.parse(String)` when no `DateTimeFormatter` is provided?**

- A) `dd/MM/yyyy` — ❌ This requires an explicit formatter.
- B) `MM-dd-yyyy` — ❌ This is not ISO-8601.
- C) `yyyy/MM/dd` — ❌ This is not ISO-8601.
- D) `yyyy-MM-dd` — ✅ Correct. ISO-8601 is the only format accepted without an explicit formatter.

**Correct: D**

---

**Q3. You want a `DateTimeFormatter` that displays dates differently depending on the user's locale. Which method should you use?**

- A) `DateTimeFormatter.ofPattern("dd-MM-yyyy")` — ❌ Custom patterns produce the same output regardless of locale.
- B) `DateTimeFormatter.ofLocalizedDate(FormatStyle.SHORT).withLocale(locale)` — ✅ Correct. `ofLocalizedDate()` is locale-sensitive, and `withLocale()` attaches the locale.
- C) `DateTimeFormatter.ofPattern("dd-MM-yyyy").withLocale(locale)` — ❌ Attaching a locale to a custom pattern does not make it locale-sensitive — the pattern is fixed.
- D) `DateTimeFormatter.ISO_LOCAL_DATE` — ❌ This is the ISO-8601 constant, not locale-sensitive.

**Correct: B**

---

### 2.4 Formatting — Numbers

#### Concept Explained

Number formatting is locale-sensitive because different regions use different characters for the thousands separator and decimal separator. Java's `NumberFormat` class (in `java.text`) handles these differences automatically when a `Locale` is provided.

`NumberFormat` is an abstract class — instances are obtained through static factory methods. The same instance can both format (number → string) and parse (string → number).

#### Syntax Rules

- `NumberFormat.getInstance(locale)` and `NumberFormat.getNumberInstance(locale)` are **identical** — both return a general-purpose number formatter
- `.format(number)` converts a number to a locale-formatted `String`
- `.parse(string)` converts a locale-formatted `String` to a `Number` — throws checked `ParseException`
- `.parse()` returns `Number`, **not** `double` or `int` — must call `.doubleValue()` or `.intValue()`
- `.setMinimumFractionDigits(n)` — pads decimal places up to `n`
- `.setMaximumFractionDigits(n)` — caps decimal places at `n`, rounding if needed
- Grouping (thousands separators) is applied by default

**Separator conventions:**

| Locale | Thousands Separator | Decimal Separator | Example |
|---|---|---|---|
| US | `,` | `.` | `1,234.5` |
| Germany | `.` | `,` | `1.234,5` |
| India | `,` | `.` | `12,34,567.89` (different grouping) |

#### Code Example (Working)

```java
import java.text.NumberFormat;
import java.util.Locale;

public class NumberFormatDemo {
    public static void main(String[] args) {

        double number = 1234567.89;

        // getInstance(locale) — general-purpose number formatter
        NumberFormat usFormat = NumberFormat.getInstance(Locale.US);
        NumberFormat deFormat = NumberFormat.getInstance(Locale.GERMANY);
        NumberFormat inFormat = NumberFormat.getInstance(new Locale("en", "IN"));

        System.out.println(usFormat.format(number)); // 1,234,567.89
        System.out.println(deFormat.format(number)); // 1.234.567,89
        System.out.println(inFormat.format(number)); // 12,34,567.89
    }
}
```

**Controlling decimal places:**

```java
import java.text.NumberFormat;
import java.util.Locale;

public class DecimalControlDemo {
    public static void main(String[] args) {

        NumberFormat fmt = NumberFormat.getInstance(Locale.US);

        fmt.setMinimumFractionDigits(2);
        fmt.setMaximumFractionDigits(4);

        System.out.println(fmt.format(1234.5));      // 1,234.50   ← min 2 applied
        System.out.println(fmt.format(1234.56789));  // 1,234.5679 ← max 4 applied (rounded)
        System.out.println(fmt.format(1234.0));      // 1,234.00   ← min 2 applied
    }
}
```

**Parsing:**

```java
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

public class ParseNumberDemo {
    public static void main(String[] args) throws ParseException {

        NumberFormat fmt = NumberFormat.getInstance(Locale.US);

        // parse: String → Number
        Number result = fmt.parse("1,234,567.89");
        System.out.println(result.doubleValue()); // 1234567.89
    }
}
```

#### Code Example (Broken)

```java
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

public class BrokenNumberParse {
    public static void main(String[] args) throws ParseException {

        NumberFormat fmt = NumberFormat.getInstance(Locale.US);

        // Trying to parse a German-formatted number with a US formatter
        Number result = fmt.parse("1.234.567,89"); // ❌
        System.out.println(result.doubleValue());  // Prints 1.234 — silently wrong!
    }
}
```

**Error produced:** No exception is thrown. The US formatter treats the first dot as a decimal separator and stops parsing there, silently returning `1.234` instead of `1234567.89`.

**Why:** `"1.234.567,89"` is formatted for `Locale.GERMANY`. The US formatter does not understand this format. Fix: use `NumberFormat.getInstance(Locale.GERMANY)` to parse German-formatted numbers.

#### Key Takeaways

- `getInstance()` and `getNumberInstance()` are identical — both return a general-purpose number formatter.
- `.parse()` returns `Number`, not a primitive — always call `.doubleValue()` or `.intValue()`.
- Always match the formatter's locale to the locale of the string being parsed. Mismatched locales cause silent data corruption, not exceptions.
- Germany flips both separators relative to the US: dot becomes thousands separator, comma becomes decimal.

#### MCQ Review

**Q1. What does `NumberFormat.getInstance(Locale.GERMANY).format(1234.5)` return?**

- A) `1,234.5` — ❌ This is US formatting.
- B) `1.234,5` — ✅ Correct. Germany uses dot as thousands separator and comma as decimal separator.
- C) `1234,5` — ❌ This would only occur if grouping were disabled; `NumberFormat` applies grouping by default.
- D) `1.234.5` — ❌ This is not valid formatting for any standard locale.

**Correct: B**

---

**Q2. What return type does `NumberFormat.parse(String)` return?**

- A) `double` — ❌ The return type is not a primitive.
- B) `int` — ❌ The return type is not a primitive.
- C) `Number` — ✅ Correct. `.parse()` returns the abstract `Number` type. Call `.doubleValue()` or `.intValue()` to extract a primitive.
- D) `String` — ❌ `.parse()` is the inverse of `.format()` — it goes from String to Number, not String to String.

**Correct: C**

---

**Q3. You call `fmt.setMinimumFractionDigits(2)` and `fmt.setMaximumFractionDigits(3)` on a US formatter, then call `fmt.format(9.1)`. What is the output?**

- A) `9.1` — ❌ `setMinimumFractionDigits(2)` pads the output to at least 2 decimal places.
- B) `9.10` — ✅ Correct. `9.1` has 1 decimal place; minimum is 2, so it is padded to `9.10`.
- C) `9.100` — ❌ Maximum is 3, but minimum is 2. Only 2 places are needed here, so no extra padding is added.
- D) `9.1000` — ❌ Maximum is 3; output cannot exceed 3 decimal places.

**Correct: B**

---

### 2.5 Formatting — Currency

#### Concept Explained

Currency formatting extends number formatting by also attaching the correct **currency symbol**, **symbol position**, and **decimal rules** for the given locale. Java handles all of this automatically through `NumberFormat.getCurrencyInstance(locale)`.

A separate `Currency` class (`java.util.Currency`) represents a specific world currency and provides metadata such as its ISO 4217 code, symbol, and default number of decimal places.

#### Syntax Rules

- `NumberFormat.getCurrencyInstance(locale)` — creates a currency formatter; **do not** use `getInstance()` for currency
- `.format(amount)` — formats a number with the currency symbol
- `.getCurrency()` — returns the `Currency` object associated with the formatter
- `.setCurrency(Currency)` — overrides the currency on an existing formatter
- `Currency.getInstance(locale)` — gets a `Currency` from a `Locale`
- `Currency.getInstance("USD")` — gets a `Currency` from an ISO 4217 currency code string
- `currency.getCurrencyCode()` — returns the ISO code e.g. `"USD"`, `"EUR"`, `"JPY"`
- `currency.getSymbol()` — returns the visual symbol e.g. `"$"`, `"€"`, `"¥"`
- `currency.getDefaultFractionDigits()` — returns the standard number of decimal places for that currency

**Default fraction digits by currency:**

| Currency | Code | Default Fraction Digits | Example |
|---|---|---|---|
| US Dollar | USD | 2 | `$1,234.56` |
| Euro | EUR | 2 | `1.234,56 €` |
| Japanese Yen | JPY | 0 | `¥1,235` |

#### Code Example (Working)

```java
import java.text.NumberFormat;
import java.util.Locale;

public class CurrencyFormatDemo {
    public static void main(String[] args) {

        double amount = 1234.56;

        NumberFormat usCurrency = NumberFormat.getCurrencyInstance(Locale.US);
        NumberFormat deCurrency = NumberFormat.getCurrencyInstance(Locale.GERMANY);
        NumberFormat jpCurrency = NumberFormat.getCurrencyInstance(Locale.JAPAN);

        System.out.println(usCurrency.format(amount)); // $1,234.56
        System.out.println(deCurrency.format(amount)); // 1.234,56 €
        System.out.println(jpCurrency.format(amount)); // ¥1,235  ← rounded, no decimals
    }
}
```

**Using the `Currency` class:**

```java
import java.text.NumberFormat;
import java.util.Currency;
import java.util.Locale;

public class CurrencyMetaDemo {
    public static void main(String[] args) {

        NumberFormat fmt = NumberFormat.getCurrencyInstance(Locale.US);

        Currency currency = fmt.getCurrency();

        System.out.println(currency.getCurrencyCode());            // USD
        System.out.println(currency.getSymbol());                  // $
        System.out.println(currency.getSymbol(Locale.GERMANY));    // $ (or USD in some JVMs)
        System.out.println(currency.getDefaultFractionDigits());   // 2

        Currency yen = Currency.getInstance(Locale.JAPAN);
        System.out.println(yen.getCurrencyCode());                 // JPY
        System.out.println(yen.getDefaultFractionDigits());        // 0
    }
}
```

**Overriding the currency:**

```java
import java.text.NumberFormat;
import java.util.Currency;
import java.util.Locale;

public class CurrencyOverrideDemo {
    public static void main(String[] args) {

        // Format a EUR amount but display it using US number formatting rules
        NumberFormat fmt = NumberFormat.getCurrencyInstance(Locale.US);
        fmt.setCurrency(Currency.getInstance("EUR"));

        System.out.println(fmt.format(1234.56)); // EUR1,234.56
    }
}
```

#### Code Example (Broken)

```java
import java.text.NumberFormat;
import java.util.Locale;

public class BrokenCurrency {
    public static void main(String[] args) {
        // Using getInstance instead of getCurrencyInstance
        NumberFormat fmt = NumberFormat.getInstance(Locale.US); // ❌
        System.out.println(fmt.format(1234.56)); // 1,234.56 — no currency symbol!
    }
}
```

**Error produced:** No exception. The output `1,234.56` is formatted correctly as a number but has no currency symbol.

**Why:** `NumberFormat.getInstance()` returns a plain number formatter. The correct method for currency is `NumberFormat.getCurrencyInstance(locale)`.

#### Key Takeaways

- `getCurrencyInstance()` is distinct from `getInstance()` — using the wrong one silently omits the currency symbol.
- JPY has 0 default fraction digits — `1234.56` is formatted as `¥1,235` (rounded).
- `getSymbol()` returns the visual symbol (`$`); `getCurrencyCode()` returns the ISO code (`USD`). These are two different methods.
- To use German number formatting rules but display a different currency, create a German formatter and call `setCurrency()` to override.

#### MCQ Review

**Q1. What output does the following produce?**
```java
NumberFormat fmt = NumberFormat.getCurrencyInstance(Locale.JAPAN);
System.out.println(fmt.format(1234.56));
```

- A) `¥1,234.56` — ❌ JPY has 0 default fraction digits; no decimal places are shown.
- B) `¥1,234` — ❌ The value rounds to 1,235, not 1,234. HALF_UP rounding is applied.
- C) `¥1,235` — ✅ Correct. JPY has 0 fraction digits, so `1234.56` is rounded up to `1235`.
- D) `JPY1,234.56` — ❌ The symbol `¥` is used, not the ISO code `JPY`.

**Correct: C**

---

**Q2. Which method returns the ISO 4217 currency code (e.g. `"USD"`, `"EUR"`) from a `Currency` object?**

- A) `getSymbol()` — ❌ This returns the visual symbol e.g. `"$"`, not the ISO code.
- B) `getCurrencyCode()` — ✅ Correct. This returns the ISO 4217 three-letter code.
- C) `getDisplayName()` — ❌ This returns a full human-readable name, not the ISO code.
- D) `getCode()` — ❌ This method does not exist on the `Currency` class.

**Correct: B**

---

**Q3. You want to format a number as currency using German formatting rules, but display the Japanese Yen symbol. Which approach is correct?**

- A) `NumberFormat.getCurrencyInstance(Locale.JAPAN)` — ❌ This uses Japanese formatting rules, not German.
- B) `NumberFormat.getCurrencyInstance(Locale.GERMANY)` with no changes — ❌ This formats in Euro, not Yen.
- C) Create a `getCurrencyInstance(Locale.GERMANY)` formatter, then call `setCurrency(Currency.getInstance("JPY"))` — ✅ Correct. This uses German number formatting rules (dot as thousands, comma as decimal) while displaying the JPY currency.
- D) Create a `getCurrencyInstance(Locale.JAPAN)` formatter, then call `setCurrency(Currency.getInstance("EUR"))` — ❌ This reverses the requirement: it applies Japanese formatting rules, not German.

**Correct: C**

---

### 2.6 Formatting — Percentages

#### Concept Explained

Percentage formatting is locale-sensitive because different regions place the `%` symbol differently and may add spacing between the number and symbol. Java's `NumberFormat.getPercentInstance(locale)` handles this automatically.

The critical rule: Java's percent formatter **multiplies the input by 100 internally**. You must pass a decimal value (`0.75` for 75%), not the percentage value (`75`).

#### Syntax Rules

- `NumberFormat.getPercentInstance(locale)` — creates a percentage formatter
- `.format(value)` — pass a decimal value (e.g. `0.75`); Java multiplies by 100 internally
- `.parse(string)` — returns `Number` in decimal form (e.g. `"75%"` → `0.75`); throws `ParseException`
- Default fraction digits for `getPercentInstance` is **0** — rounding is applied
- `setMinimumFractionDigits(n)` and `setMaximumFractionDigits(n)` control decimal precision
- Default rounding mode is **HALF_UP**

**Symbol position by locale:**

| Locale | Example |
|---|---|
| US | `75%` (symbol immediately after, no space) |
| Germany | `75 %` (space before symbol) |
| Turkey | `%75` (symbol before number) |

#### Code Example (Working)

```java
import java.text.NumberFormat;
import java.util.Locale;

public class PercentFormatDemo {
    public static void main(String[] args) {

        double value = 0.75; // represents 75%

        NumberFormat usPercent = NumberFormat.getPercentInstance(Locale.US);
        NumberFormat dePercent = NumberFormat.getPercentInstance(Locale.GERMANY);

        System.out.println(usPercent.format(value)); // 75%
        System.out.println(dePercent.format(value)); // 75 %

        System.out.println(usPercent.format(1.5));   // 150%
    }
}
```

**Controlling decimal places:**

```java
import java.text.NumberFormat;
import java.util.Locale;

public class PercentDecimalDemo {
    public static void main(String[] args) {

        NumberFormat fmt = NumberFormat.getPercentInstance(Locale.US);

        // Default — no decimal places
        System.out.println(fmt.format(0.7555)); // 76%  ← rounded, no decimals by default

        // With decimal places
        fmt.setMinimumFractionDigits(2);
        System.out.println(fmt.format(0.7555)); // 75.55%

        fmt.setMaximumFractionDigits(1);
        System.out.println(fmt.format(0.7555)); // 75.6% ← max 1 decimal, rounded
    }
}
```

**Parsing:**

```java
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

public class PercentParseDemo {
    public static void main(String[] args) throws ParseException {

        NumberFormat fmt = NumberFormat.getPercentInstance(Locale.US);

        // parse: String → Number (returns the decimal form)
        Number result = fmt.parse("75%");
        System.out.println(result.doubleValue()); // 0.75
    }
}
```

**All four `NumberFormat` factory methods:**

```java
import java.text.NumberFormat;
import java.util.Locale;

public class AllFormatsDemo {
    public static void main(String[] args) {

        double value = 1234.5;

        System.out.println(NumberFormat.getInstance(Locale.US).format(value));           // 1,234.5
        System.out.println(NumberFormat.getNumberInstance(Locale.US).format(value));     // 1,234.5
        System.out.println(NumberFormat.getCurrencyInstance(Locale.US).format(value));   // $1,234.50
        System.out.println(NumberFormat.getPercentInstance(Locale.US).format(0.75));     // 75%
    }
}
```

#### Code Example (Broken)

```java
import java.text.NumberFormat;
import java.util.Locale;

public class BrokenPercent {
    public static void main(String[] args) {

        NumberFormat fmt = NumberFormat.getPercentInstance(Locale.US);

        // Passing 75 instead of 0.75
        System.out.println(fmt.format(75)); // ❌ Prints 7,500% — not 75%
    }
}
```

**Error produced:** No exception. Output is `7,500%`.

**Why:** `getPercentInstance` multiplies the input by 100 internally. Passing `75` results in `75 × 100 = 7500`, formatted as `7,500%`. Always pass the decimal form: `0.75` for 75%.

#### Key Takeaways

- Always pass the decimal form to `getPercentInstance`: `0.75` for 75%, not `75`. Java multiplies by 100 internally.
- Default fraction digits for percent is **0** — `format(0.1255)` gives `13%`, not `12.55%`. Use `setMinimumFractionDigits()` to change this.
- `.parse("75%")` returns `0.75` (decimal form), not `75`. Parsing is the exact inverse of formatting.
- `getInstance()` and `getNumberInstance()` are identical — this is frequently tested on the OCP exam.

#### MCQ Review

**Q1. What does the following print?**
```java
NumberFormat fmt = NumberFormat.getPercentInstance(Locale.US);
System.out.println(fmt.format(0.1255));
```

- A) `0.13%` — ❌ The formatter multiplies by 100 first; `0.1255 × 100 = 12.55`, not `0.13`.
- B) `12.55%` — ❌ Default fraction digits for percent is 0; decimal places are not shown without `setMinimumFractionDigits()`.
- C) `13%` — ✅ Correct. `0.1255 × 100 = 12.55`, rounded to 0 decimal places with HALF_UP = `13%`.
- D) `12%` — ❌ HALF_UP rounding rounds `12.55` up to `13`, not down to `12`.

**Correct: C**

---

**Q2. You call `NumberFormat.getPercentInstance(Locale.US).parse("40%")`. What does `.doubleValue()` on the result return?**

- A) `40.0` — ❌ Parsing is the inverse of formatting; `40%` was produced from `0.4`, so parsing returns `0.4`.
- B) `0.4` — ✅ Correct. `parse()` returns the decimal form — the value that, when formatted, would produce the original string.
- C) `4.0` — ❌ No mathematical basis for this result.
- D) `0.04` — ❌ `40%` corresponds to `0.4`, not `0.04`.

**Correct: B**

---

**Q3. Which two `NumberFormat` factory methods produce identical output for the same number and locale?**

- A) `getInstance()` and `getCurrencyInstance()` — ❌ `getCurrencyInstance()` adds a currency symbol; `getInstance()` does not.
- B) `getInstance()` and `getPercentInstance()` — ❌ `getPercentInstance()` multiplies by 100 and adds `%`; `getInstance()` does neither.
- C) `getInstance()` and `getNumberInstance()` — ✅ Correct. These two methods are identical — both return a general-purpose number formatter.
- D) `getNumberInstance()` and `getCurrencyInstance()` — ❌ `getCurrencyInstance()` adds a currency symbol.

**Correct: C**

---

## 3. Important APIs & Methods

---

### `java.util.Locale`

**Purpose:** Represents a specific language/country/region. Passed as a parameter to locale-sensitive formatting and resource-loading classes.

**Usage Example:**
```java
Locale locale = Locale.of("fr", "FR");
System.out.println(locale.getLanguage()); // fr
System.out.println(locale.getCountry());  // FR
```

**Common Pitfall:** Using wrong case: `new Locale("EN", "us")` silently creates an invalid locale. No exception is thrown. Language must be lowercase; country must be uppercase.

---

### `java.util.Locale.Builder`

**Purpose:** The most flexible and non-deprecated way to construct a `Locale` with full control over all fields.

**Usage Example:**
```java
Locale locale = new Locale.Builder()
                    .setLanguage("ja")
                    .setRegion("JP")
                    .build();
```

**Common Pitfall:** Forgetting to call `.build()` — the builder does not produce a `Locale` until `build()` is called.

---

### `java.util.ResourceBundle`

**Purpose:** Loads locale-specific `.properties` files from the classpath at runtime. Enables externalized, translatable string management.

**Usage Example:**
```java
ResourceBundle bundle = ResourceBundle.getBundle("messages", Locale.of("fr", "FR"));
System.out.println(bundle.getString("greeting")); // Bonjour
```

**Common Pitfall:** (1) File name case mismatch on Linux/macOS throws `MissingResourceException`. (2) Files not on the classpath are not found even if they exist on the filesystem.

---

### `java.text.DateFormat`

**Purpose:** Legacy locale-sensitive date formatter. Still tested on the OCP exam.

**Usage Example:**
```java
DateFormat fmt = DateFormat.getDateInstance(DateFormat.FULL, Locale.US);
System.out.println(fmt.format(new Date())); // Saturday, April 25, 2026
```

**Common Pitfall:** `DateFormat` is **not thread-safe**. Sharing a single instance across threads causes unpredictable results. Create a new instance per thread or switch to `DateTimeFormatter`.

---

### `java.time.format.DateTimeFormatter`

**Purpose:** Modern, thread-safe, immutable date/time formatter. Preferred over `DateFormat` for all new code.

**Usage Example:**
```java
DateTimeFormatter fmt = DateTimeFormatter
        .ofLocalizedDate(FormatStyle.FULL)
        .withLocale(Locale.GERMANY);
System.out.println(LocalDate.of(2026, 4, 25).format(fmt)); // Samstag, 25. April 2026
```

**Common Pitfall:** `ofPattern()` does not respond to locale. Use `ofLocalizedDate()` + `withLocale()` for true locale-sensitive output.

---

### `java.text.NumberFormat` — `getInstance` / `getNumberInstance`

**Purpose:** General-purpose locale-sensitive number formatter. Both methods are identical.

**Usage Example:**
```java
NumberFormat fmt = NumberFormat.getInstance(Locale.GERMANY);
System.out.println(fmt.format(1234.5)); // 1.234,5
```

**Common Pitfall:** Parsing a number formatted for a different locale (e.g. parsing a German-formatted string with a US formatter) silently returns a truncated or wrong value.

---

### `java.text.NumberFormat` — `getCurrencyInstance`

**Purpose:** Locale-sensitive currency formatter. Automatically applies the correct symbol, position, spacing, and decimal rules.

**Usage Example:**
```java
NumberFormat fmt = NumberFormat.getCurrencyInstance(Locale.JAPAN);
System.out.println(fmt.format(1234.56)); // ¥1,235
```

**Common Pitfall:** Using `getInstance()` instead of `getCurrencyInstance()` omits the currency symbol with no exception.

---

### `java.text.NumberFormat` — `getPercentInstance`

**Purpose:** Locale-sensitive percentage formatter. Multiplies the input by 100 internally.

**Usage Example:**
```java
NumberFormat fmt = NumberFormat.getPercentInstance(Locale.US);
System.out.println(fmt.format(0.75)); // 75%
```

**Common Pitfall:** Passing `75` instead of `0.75` produces `7,500%`. Always pass the decimal form.

---

### `java.util.Currency`

**Purpose:** Represents a world currency. Provides metadata: ISO code, symbol, and default fraction digits. Used with `NumberFormat` to inspect or override currency settings.

**Usage Example:**
```java
Currency usd = Currency.getInstance(Locale.US);
System.out.println(usd.getCurrencyCode());          // USD
System.out.println(usd.getSymbol());                // $
System.out.println(usd.getDefaultFractionDigits()); // 2
```

**Common Pitfall:** Confusing `getSymbol()` (returns `"$"`) with `getCurrencyCode()` (returns `"USD"`). These are two distinct methods returning different things.

---

### ⚠️ `java.util.ResourceBundle.Control` — Not covered in session — included for completeness

**Purpose:** Allows customisation of the bundle-loading strategy — e.g. custom file formats, caching strategies, fallback behaviour.

**Usage Example:**
```java
ResourceBundle.Control control = ResourceBundle.Control.getNoFallbackControl(
        ResourceBundle.Control.FORMAT_DEFAULT);
ResourceBundle bundle = ResourceBundle.getBundle("messages", Locale.of("fr","FR"), control);
```

**Common Pitfall:** Using `Control` with named modules (Java 9+) throws `UnsupportedOperationException`. Use `ResourceBundleProvider` in modular applications instead.

---

### ⚠️ `java.text.SimpleDateFormat` — Not covered in session — included for completeness

**Purpose:** Legacy subclass of `DateFormat` allowing custom date patterns (e.g. `"dd/MM/yyyy HH:mm:ss"`).

**Usage Example:**
```java
SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy", Locale.US);
System.out.println(sdf.format(new Date())); // 25/04/2026
```

**Common Pitfall:** Like `DateFormat`, `SimpleDateFormat` is **not thread-safe**. Also, pattern letters are case-sensitive: `MM` = month, `mm` = minutes.

---

### ⚠️ `java.time.format.FormatStyle` — Not covered independently — used within `DateTimeFormatter`

**Purpose:** Enum providing four levels of date/time formatting verbosity: `SHORT`, `MEDIUM`, `LONG`, `FULL`.

**Usage Example:**
```java
DateTimeFormatter fmt = DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG)
                                         .withLocale(Locale.US);
```

**Common Pitfall:** `FormatStyle` and `DateFormat.SHORT/MEDIUM/LONG/FULL` constants are from different APIs and are not interchangeable.

---

### ⚠️ `java.text.DecimalFormat` — Not covered in session — included for completeness

**Purpose:** Subclass of `NumberFormat` that allows fully custom number patterns (e.g. `"#,##0.00"`). Used when `getInstance()` does not provide enough control.

**Usage Example:**
```java
DecimalFormat df = new DecimalFormat("#,##0.00");
System.out.println(df.format(1234567.5)); // 1,234,567.50
```

**Common Pitfall:** `DecimalFormat` patterns are not locale-sensitive by default. To make them locale-sensitive, pass a `DecimalFormatSymbols` object for the target locale.

---

## 4. Common Mistakes & Pitfalls

### Locale Construction

| Mistake | Consequence | Fix |
|---|---|---|
| `new Locale("EN", "us")` — wrong case | Silent invalid locale; no exception | Language lowercase, country uppercase always |
| Using deprecated `new Locale()` in Java 19+ | Deprecation warning | Use `Locale.of()` or `Locale.Builder` |

---

### ResourceBundle

| Mistake | Consequence | Fix |
|---|---|---|
| Wrong case in base name (e.g. `"Messages"` vs `"messages"`) | `MissingResourceException` on Linux/macOS | Match file name exactly |
| `.properties` file not on classpath | `MissingResourceException` | Place files in `src/main/resources` or equivalent |
| No default `baseName.properties` file | `MissingResourceException` for any unmatched locale | Always provide a default fallback file |

---

### Date Formatting

| Mistake | Consequence | Fix |
|---|---|---|
| `LocalDate.parse("25/04/2026")` — no formatter | `DateTimeParseException` | Always pass formatter for non-ISO strings |
| Using `ofPattern()` and expecting locale-sensitive output | Same output regardless of locale | Use `ofLocalizedDate()` + `withLocale()` |
| Sharing a `DateFormat` instance across threads | Unpredictable / corrupt output | Create per-thread instance or use `DateTimeFormatter` |

---

### Number Formatting

| Mistake | Consequence | Fix |
|---|---|---|
| Parsing German-formatted string with US formatter | Silently truncated value (e.g. `1.234` instead of `1234567.89`) | Match formatter locale to string locale |
| Treating `.parse()` return as `double` | Compilation error | `.parse()` returns `Number`; call `.doubleValue()` |
| Forgetting to handle `ParseException` | Compilation error | `.parse()` is a checked exception; use try-catch or declare throws |

---

### Currency Formatting

| Mistake | Consequence | Fix |
|---|---|---|
| Using `getInstance()` instead of `getCurrencyInstance()` | No currency symbol in output; no exception | Always use `getCurrencyInstance()` for currency |
| Confusing `getSymbol()` and `getCurrencyCode()` | Wrong value retrieved | `getSymbol()` → `"$"`, `getCurrencyCode()` → `"USD"` |
| Not accounting for JPY's 0 fraction digits | `1234.56` formatted as `¥1,235` unexpectedly | Check `getDefaultFractionDigits()` for the target currency |

---

### Percentage Formatting

| Mistake | Consequence | Fix |
|---|---|---|
| Passing `75` instead of `0.75` to percent formatter | `7,500%` output; no exception | Always pass decimal form: `0.75` for 75% |
| Expecting decimal places without setting them | `13%` instead of `12.55%` | Call `setMinimumFractionDigits(n)` explicitly |
| Expecting `parse("40%")` to return `40.0` | Returns `0.4` instead | `parse()` is the inverse of `format()` — returns decimal form |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| **Locales** | Represent a language + country region | `Locale.of("en","US")`, `Locale.getDefault()` | Language lowercase, country uppercase — wrong case is a silent bug |
| **Resource Bundles** | Load locale-specific `.properties` files at runtime | `ResourceBundle.getBundle(name, locale)`, `.getString(key)` | File name case-sensitivity; files must be on classpath; always provide a default fallback |
| **Date Formatting (Legacy)** | Locale-sensitive date formatting with style levels | `DateFormat.getDateInstance(style, locale)`, `.format(date)` | Not thread-safe; share carefully |
| **Date Formatting (Modern)** | Thread-safe, immutable locale-sensitive date formatting | `DateTimeFormatter.ofLocalizedDate(style).withLocale(locale)` | `parse()` with no formatter requires ISO-8601; `ofPattern()` is not locale-sensitive |
| **Number Formatting** | Locale-sensitive general number formatting | `NumberFormat.getInstance(locale)`, `.format()`, `.parse()` | `parse()` returns `Number`; mismatched locale in parse silently corrupts data |
| **Currency Formatting** | Number formatting with correct currency symbol and rules | `NumberFormat.getCurrencyInstance(locale)`, `Currency.getInstance()` | Use `getCurrencyInstance()` not `getInstance()`; JPY has 0 fraction digits |
| **Percentage Formatting** | Number formatting as a percentage (×100 applied internally) | `NumberFormat.getPercentInstance(locale)`, `.format(0.75)` | Pass decimal form (`0.75`), not `75`; default is 0 fraction digits with HALF_UP rounding |

---

## 6. Revision Checklist

Use this list to self-assess before an exam or interview. Check off each item when you can explain or demonstrate it without referring to notes.

### Locales
- [ ] I can explain what a `Locale` is and why it does not format anything on its own
- [ ] I know the correct case for language codes (lowercase) and country codes (uppercase)
- [ ] I can create a `Locale` using `Locale.of()`, `new Locale()`, `Locale.Builder`, and built-in constants
- [ ] I know that wrong-case Locale construction is a silent bug — no exception is thrown
- [ ] I can use `getLanguage()`, `getCountry()`, and `getDisplayName()` correctly
- [ ] I know what `Locale.getDefault()` returns and where its value comes from

### Resource Bundles
- [ ] I can explain the naming convention for `.properties` files (`baseName_language_country.properties`)
- [ ] I can describe the three-step fallback chain and the order Java searches
- [ ] I know that `MissingResourceException` is thrown when no bundle is found at any level
- [ ] I know that file names are case-sensitive on Linux/macOS
- [ ] I know that `.properties` files must be on the classpath
- [ ] I understand why a default `baseName.properties` file is essential
- [ ] I can use `getBundle()`, `getString()`, `keySet()`, and `containsKey()`

### Date Formatting
- [ ] I can distinguish between the legacy `DateFormat` API and the modern `DateTimeFormatter` API
- [ ] I know the four style levels: `SHORT`, `MEDIUM`, `LONG`, `FULL` and example output for each
- [ ] I know that `LocalDate.parse(String)` with no formatter requires ISO-8601 (`yyyy-MM-dd`)
- [ ] I know that `DateTimeFormatter.ofPattern()` is NOT locale-sensitive
- [ ] I can use `ofLocalizedDate(FormatStyle)` + `withLocale(locale)` for locale-sensitive formatting
- [ ] I know that `DateFormat` is not thread-safe, and `DateTimeFormatter` is thread-safe and immutable
- [ ] I can both format (`date.format(formatter)`) and parse (`LocalDate.parse(string, formatter)`)

### Number Formatting
- [ ] I know that `getInstance()` and `getNumberInstance()` are identical
- [ ] I know the separator conventions for US (`,` thousands, `.` decimal) and Germany (`.` thousands, `,` decimal)
- [ ] I know that `.parse()` returns `Number`, not a primitive, and requires `.doubleValue()` or `.intValue()`
- [ ] I know that `.parse()` throws checked `ParseException`
- [ ] I can use `setMinimumFractionDigits()` and `setMaximumFractionDigits()`
- [ ] I know that parsing a locale-formatted string with the wrong locale's formatter is a silent data corruption bug

### Currency Formatting
- [ ] I know to use `getCurrencyInstance(locale)`, not `getInstance()`, for currency
- [ ] I can explain the difference between `getSymbol()` (e.g. `$`) and `getCurrencyCode()` (e.g. `USD`)
- [ ] I know that JPY has 0 default fraction digits and can explain the rounding behaviour
- [ ] I can use `Currency.getInstance(locale)` and `Currency.getInstance("USD")`
- [ ] I can use `getDefaultFractionDigits()` on a `Currency` object
- [ ] I know how to override the currency on an existing formatter using `setCurrency()`

### Percentage Formatting
- [ ] I know that `getPercentInstance()` multiplies by 100 internally — input must be decimal form
- [ ] I know the default fraction digit count for percent is 0, with HALF_UP rounding
- [ ] I can explain what `parse("75%")` returns and why (returns `0.75`)
- [ ] I can list all four `NumberFormat` factory methods and state which two are identical
- [ ] I know that the `%` symbol position varies by locale (before the number in some locales)

---

*Document covers: Java Localization — Locales, Resource Bundles, and Formatting (Dates, Numbers, Currency, Percentages)*
