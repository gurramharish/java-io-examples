# Comprehensive Guide to Java I/O: Streams, Readers, and Writers

Java’s `java.io` package uses the **Decorator Design Pattern** extensively. This means you typically combine classes (e.g., wrapping a basic file reader inside a buffered reader) to get the specific functionality and performance you need.

The API is split into two major hierarchies based on the type of data being processed:
1. **Byte Streams** (`InputStream` and `OutputStream`): For binary data (images, audio, zip files, raw bytes).
2. **Character Streams** (`Reader` and `Writer`): For text data. These handle character encoding automatically (e.g., converting UTF-8 bytes to Java's internal 16-bit `char`).

---

## 1. Byte Streams (`InputStream` & `OutputStream`)
Use these when working with raw, binary data that is not meant to be read as human-readable text.

### Core Classes & When to Use Them
| Class Name | Counterpart | Purpose & When to Use |
| :--- | :--- | :--- |
| **`FileInputStream`** | **`FileOutputStream`** | **Use when:** Reading/writing raw bytes directly to/from a file. *Usually wrapped in a Buffered stream.* |
| **`BufferedInputStream`** | **`BufferedOutputStream`** | **Use when:** You want to improve performance. It prevents hitting the physical disk for every single byte by storing data in memory chunks. |
| **`ByteArrayInputStream`** | **`ByteArrayOutputStream`** | **Use when:** You need to read/write bytes to a memory array (`byte[]`) rather than a physical file or network connection. |
| **`DataInputStream`** | **`DataOutputStream`** | **Use when:** You need to write Java primitives (`int`, `boolean`, `double`) directly to a binary stream in a machine-independent format. |
| **`ObjectInputStream`** | **`ObjectOutputStream`** | **Use when:** You need to serialize/deserialize entire Java objects (the class must implement `Serializable`). |

---

## 2. Character Streams (`Reader` & `Writer`)
Use these when working with text (Strings, `.txt` files, JSON, CSV, etc.). They safely handle encoding mapping between raw bytes and characters.

### Core Classes & When to Use Them
| Class Name | Counterpart | Purpose & When to Use |
| :--- | :--- | :--- |
| **`FileReader`** | **`FileWriter`** | **Use when:** Reading/writing plain text files. (In modern Java, you can pass a `Charset` to these constructors). |
| **`BufferedReader`** | **`BufferedWriter`** | **Use when:** Reading/writing text efficiently. `BufferedReader` is highly favored because of its `readLine()` method, which reads text line-by-line. |
| **`InputStreamReader`** | **`OutputStreamWriter`** | **Use when:** You need a "Bridge" from Byte Streams to Character Streams. For example, reading text from a raw `Socket.getInputStream()` using a specific charset like UTF-8. |
| **`StringReader`** | **`StringWriter`** | **Use when:** You need to treat an in-memory `String` as if it were a stream of text (e.g., feeding a string into an XML parser that expects a `Reader`). |
| **`CharArrayReader`** | **`CharArrayWriter`** | **Use when:** Similar to StringReader/Writer, but backed by a `char[]` array in memory. |
| **`PrintWriter`** | *N/A* | **Use when:** You want to write formatted text (like `printf`). Often used for logging or writing to the console (`System.out` is a PrintStream, similar concept). |

---

## 3. Decision Tree: How to choose?

1. **Is the data text?** - Yes → Use `Reader` / `Writer`.
   - No (It's an image/video/binary) → Use `InputStream` / `OutputStream`.
2. **Where is the data coming from / going to?**
   - File? → Use `File...` classes.
   - Memory? → Use `ByteArray...` or `String...` classes.
   - Network Socket? → Use the socket's basic `InputStream` / `OutputStream` and wrap it.
3. **Do I need performance?**
   - Yes (Always true for Files/Network) → Wrap your base stream in `Buffered...`.
4. **Do I need to handle specific encodings?**
   - Yes → Use `InputStreamReader` or `OutputStreamWriter` and specify `StandardCharsets.UTF_8`.

---

## 4. Code Examples (Common Scenarios)

The examples below outline standard boilerplate code. Note the use of **Try-With-Resources** (`try (...)`), which is best practice to guarantee streams are closed automatically, preventing memory/file-lock leaks.

### 1. Read Text File Efficiently

**Classes Used:** `FileReader`, `BufferedReader`

```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) { e.printStackTrace(); }
```

### 2. Write Text File Efficiently

**Classes Used:** `FileWriter`, `BufferedWriter`

```java
try (BufferedWriter bw = new BufferedWriter(new FileWriter("out.txt"))) {
    bw.write("Hello World!");
    bw.newLine(); // OS-independent new line
    bw.write("Line 2");
} catch (IOException e) { e.printStackTrace(); }
```

### 3. Read Binary File (e.g., Image)

**Classes Used:** `FileInputStream`, `BufferedInputStream`

```java
try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream("image.jpg"))) {
    byte[] buffer = new byte[4096];
    int bytesRead;
    while ((bytesRead = bis.read(buffer)) != -1) {
        // Process the buffer
    }
} catch (IOException e) { e.printStackTrace(); }
```

### 4. Bridge: Byte Stream to Text (with Encoding)

**Classes Used:** `FileInputStream`, `InputStreamReader`, `BufferedReader`

```java
// Great for reading text from networks or non-standard encodings
try (BufferedReader br = new BufferedReader(
        new InputStreamReader(new FileInputStream("data.txt"), StandardCharsets.UTF_8))) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) { e.printStackTrace(); }
```

### 5. Read/Write Java Objects (Serialization)

**Classes Used:** `ObjectOutputStream`, `FileOutputStream`

```java
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("obj.dat"))) {
    MyObject obj = new MyObject(); // Must implement Serializable
    oos.writeObject(obj);
} catch (IOException e) { e.printStackTrace(); }
```

### 6. Write Formatted Text to File

**Classes Used:** `PrintWriter`, `FileWriter`

```java
try (PrintWriter pw = new PrintWriter(new FileWriter("report.txt"))) {
    pw.printf("User %s logged in at %d", "Alice", 1030);
    pw.println();
} catch (IOException e) { e.printStackTrace(); }
```
