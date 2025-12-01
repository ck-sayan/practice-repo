# 🧠 **HTML Learning Log**

---

## **📅 Day 1**

### **📚 Topics Covered**

#### 🏷️ **Heading Tags**

* Learned about `<h1>` to `<h6>` — used to define headings in HTML.

#### ⚙️ **HTML Boilerplate**

* Basic structure of an HTML document includes:

  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <title>Page Title</title>
    </head>
    <body>
      <!-- Content goes here -->
    </body>
  </html>
  ```

#### ✍️ **Paragraph Tag**

* Used `<p>` to define paragraphs.

#### 📏 **Horizontal Line and Line Break**

* `<hr>` — inserts a horizontal line to separate content.
* `<br>` — inserts a single line break.

#### 🧾 **Preformatted Text Tag**

* `<pre>` — preserves spaces, tabs, and line breaks exactly as written in the HTML source.

#### 🔗 **Hyperlinks (`<a>` Tag) and Attributes**

* **`href`** — specifies the link destination.
* **`target="_blank"`** — opens the link in a new tab.
* **`title`** — shows extra info as a tooltip when hovered.

---

## **📅 Day 2**

### **📚 Topics Covered**

#### 🖼️ **Image Tag (`<img>`)**

* Used to display images on a webpage.
* **Attributes:**

  * `src` → specifies the image path or URL.
  * `alt` → provides alternate text if the image fails to load.
  * `height`, `width` → control the image dimensions.

---

#### 🎵 **Audio Tag (`<audio>`)**

* Used to embed and play audio files.
* **Attributes:**

  * `controls` → adds playback options (play, pause, volume, etc.).
  * `autoplay` → plays audio automatically when the page loads.
  * `muted` → mutes the audio by default.
  * `loop` → repeats the audio automatically.
* Can include multiple `<source>` elements for formats like `.mp3` and `.wav`.

---

#### 🎬 **Video Tag (`<video>`)**

* Used to embed video content on a webpage.
* **Attributes:**

  * `controls` → shows video playback options.
  * `autoplay` → plays video automatically on load.
  * `loop` → repeats the video.
  * `muted` → mutes the video by default.
  * `width` → sets the video width.
* Can include multiple `<source>` tags for different formats.
* Comments can be added with:

  ```html
  <!-- This is a comment -->
  ```

---

#### 🧩 **Favicons (`<link rel="icon">`)**

* Used to display a small icon (favicon) on the browser tab.
* Added inside the `<head>` section using the `<link>` tag.
* **Attributes:**

  * `rel="icon"` → specifies the link is for a favicon.
  * `type="image/png"` → defines the file type.
  * `href` → path or URL of the icon.
* Favicons help in branding and give a professional look to the website.


## **📅 Day 3**

### **📚 Topics Covered**

#### ✨ **Text Formatting Tags**

*File: `textformatting.html`*

* Learned how to style and modify inline text using HTML tags.
* **Tags Covered:**

  * `<b>` — bold text
  * `<i>` — italic text
  * `<u>` — underlined text
  * `<del>` — strikethrough (deleted) text
  * `<big>` — larger text
  * `<small>` — smaller text
  * `<sub>` — subscript text
  * `<sup>` — superscript text
  * `<tt>` — monospaced text
  * `<mark>` — highlighted text
  * `<marquee>` — scrolling text (deprecated but fun to test)

---

#### 🧱 **Span & Div Tags**

*File: `span&div.html`*

* **`<span>`** → inline container used to style small portions of text or content.
* **`<div>`** → block-level container used to group and style larger sections of content.
* Both tags can use inline CSS (`style=""`) for quick formatting.
* Example:

  ```html
  <span style="background-color: yellow;">Inline styling example</span>
  <div style="background-color: lightblue;">Block container example</div>
  ```

---

#### 📋 **HTML Lists**

*File: `lists.html`*

* Learned about the three main types of lists in HTML.
* **Unordered List (`<ul>`):** Displays items with bullet points.
* **Ordered List (`<ol>`):** Displays items with numbers or letters.
* **Description List (`<dl>`):** Used for terms and their definitions, with `<dt>` and `<dd>` tags.
* Lists can be **nested** (lists inside other lists).
