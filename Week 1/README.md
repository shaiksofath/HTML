# 🌐 HTML – WEEK 1 COMPLETE NOTES
### Beginner to Intermediate | Day 1 – Day 7

🎯 **Week 1 Goal:** Understand HTML fundamentals and become capable of creating structured webpages using HTML.

---

# 🚀 DAY 1 – INTRODUCTION TO HTML

## 1. What is HTML?

HTML stands for **HyperText Markup Language**.

HTML is used to create the structure of webpages.

### Uses of HTML
- Creating webpages.
- Adding headings and paragraphs.
- Adding images and links.
- Creating tables and forms.
- Organizing website content.

### Website Technologies

| Technology | Purpose |
|---|---|
| HTML | Structure |
| CSS | Styling |
| JavaScript | Functionality |

## 2. How HTML Works

1. Developer writes HTML code.
2. Browser reads the HTML.
3. Browser converts HTML into a webpage.
4. User views the webpage.

Examples of browsers: Chrome, Firefox, Edge.

## 3. Basic HTML Structure

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My First Website</title>
    </head>

    <body>
        <h1>Welcome to HTML</h1>
        <p>Hello! I am learning HTML.</p>
    </body>
</html>
```

### Explanation

| Tag | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares HTML5 |
| `<html>` | Root element |
| `<head>` | Contains page information |
| `<title>` | Browser tab title |
| `<body>` | Visible webpage content |
| `<h1>` | Main heading |
| `<p>` | Paragraph |

## 4. HTML Headings

HTML provides six heading levels.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

- H1 is the most important heading.
- H6 is the least important heading.

## 5. Paragraph Tag

The `<p>` tag is used to write paragraphs.

```html
<p>HTML is easy to learn.</p>
<p>I am learning web development.</p>
```

## 6. Line Break and Horizontal Line

```html
<p>Hello<br>World</p>

<hr>
```

- `<br>` – Creates a line break.
- `<hr>` – Creates a thematic break.

Both are void elements.

---

# 🔥 DAY 2 – HTML TEXT FORMATTING

## 1. Text Formatting Tags

| Tag | Purpose |
|---|---|
| `<b>` | Bold text |
| `<strong>` | Important text |
| `<i>` | Italic text |
| `<em>` | Emphasized text |
| `<u>` | Underlined text |
| `<mark>` | Highlighted text |
| `<small>` | Smaller text |
| `<del>` | Deleted text |
| `<ins>` | Inserted text |
| `<sub>` | Subscript |
| `<sup>` | Superscript |

## 2. Example

```html
<html>
<head>
    <title>Text Formatting</title>
</head>
<body>

    <b>Bold Text</b><br>
    <strong>Important Text</strong><br>
    <i>Italic Text</i><br>
    <em>Emphasized Text</em><br>
    <u>Underlined Text</u><br>
    <mark>Highlighted Text</mark><br>
    <small>Small Text</small><br>
    <del>Deleted Text</del><br>
    <ins>Inserted Text</ins><br>

    H<sub>2</sub>O<br>
    X<sup>2</sup>

</body>
</html>
```

## 3. Difference Between B and STRONG

- `<b>` makes text bold.
- `<strong>` indicates important text.

Similarly:

- `<i>` represents alternate voice or mood.
- `<em>` indicates emphasis.

## 4. HTML Comments

Comments are not displayed in the browser.

```html
<!-- This is an HTML comment -->

<p>Hello World</p>
```

VS Code shortcut: `Ctrl + /`

## 5. HTML Entities

HTML entities display special characters.

| Entity | Output |
|---|---|
| `&nbsp;` | Non-breaking space |
| `&lt;` | < |
| `&gt;` | > |
| `&amp;` | & |
| `&copy;` | © |
| `&reg;` | ® |
| `&hearts;` | ♥ |

Example:

```html
<p>5 &lt; 10</p>
<p>Copyright &copy; 2026</p>
<p>I &hearts; HTML</p>
```

## 6. Preformatted Text

The `<pre>` tag preserves spaces and line breaks.

```html
<pre>
Name: Sofath
Course: B.Tech CSE
Year: 3rd Year
</pre>
```

---

# 🌍 DAY 3 – LINKS, IMAGES AND LISTS

## 1. HTML Links

The `<a>` tag is called the anchor tag.

It is used to create hyperlinks.

### Syntax

```html
<a href="URL">Link Text</a>
```

### Example

```html
<a href="https://www.google.com">Open Google</a>
```

### Open Link in New Tab

```html
<a href="https://www.google.com" target="_blank">
    Google
</a>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `href` | Specifies destination |
| `target="_blank"` | Opens in a new tab |
| `title` | Provides additional information |

Security best practice:

```html
<a href="https://example.com"
   target="_blank"
   rel="noopener noreferrer">
   Visit Website
</a>
```

## 2. Internal Links

Internal links navigate to another section of the same webpage.

```html
<a href="#about">Go to About</a>

<h2 id="about">About Us</h2>
<p>This is the about section.</p>
```

## 3. Email Links

```html
<a href="mailto:example@gmail.com">
    Send Email
</a>
```

## 4. HTML Images

The `<img>` tag is used to display images.

### Syntax

```html
<img src="image.jpg" alt="Description">
```

### Example

```html
<img src="photo.jpg"
     alt="My Profile Photo"
     width="300"
     height="200">
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `src` | Image location |
| `alt` | Alternative text |
| `width` | Image width |
| `height` | Image height |

Note: `<img>` is a void element.

## 5. Ordered List

An ordered list displays items with numbers.

```html
<ol>
    <li>Java</li>
    <li>Python</li>
    <li>HTML</li>
</ol>
```

Output:
1. Java
2. Python
3. HTML

## 6. Unordered List

An unordered list displays items with bullets.

```html
<ul>
    <li>Java</li>
    <li>Python</li>
    <li>HTML</li>
</ul>
```

## 7. Description List

Used to display terms and their descriptions.

```html
<dl>
    <dt>HTML</dt>
    <dd>Structure of webpages.</dd>

    <dt>CSS</dt>
    <dd>Styling of webpages.</dd>
</dl>
```

Tags:
- `<dl>` – Description list.
- `<dt>` – Description term.
- `<dd>` – Description details.

---

# 📊 DAY 4 – HTML TABLES

## 1. What is an HTML Table?

An HTML table is used to display data in rows and columns.

Examples:
- Student marks.
- Employee details.
- Product information.
- Timetables.

## 2. Table Tags

| Tag | Purpose |
|---|---|
| `<table>` | Creates a table |
| `<tr>` | Creates a table row |
| `<th>` | Creates a header cell |
| `<td>` | Creates a data cell |
| `<caption>` | Table title |
| `<thead>` | Table header section |
| `<tbody>` | Table body section |
| `<tfoot>` | Table footer section |

## 3. Basic Table Example

```html
<html>
<head>
    <title>Student Table</title>
</head>
<body>

<table border="1">

    <tr>
        <th>Roll No</th>
        <th>Name</th>
        <th>Marks</th>
    </tr>

    <tr>
        <td>101</td>
        <td>Sofath</td>
        <td>95</td>
    </tr>

    <tr>
        <td>102</td>
        <td>Rahul</td>
        <td>90</td>
    </tr>

</table>

</body>
</html>
```

## 4. Colspan

Colspan is used to combine multiple columns.

```html
<table border="1">
    <tr>
        <th colspan="2">Student Details</th>
    </tr>

    <tr>
        <td>Name</td>
        <td>Sofath</td>
    </tr>
</table>
```

## 5. Rowspan

Rowspan is used to combine multiple rows.

```html
<table border="1">
    <tr>
        <th rowspan="2">Name</th>
        <td>Sofath</td>
    </tr>

    <tr>
        <td>Rahul</td>
    </tr>
</table>
```

## 6. Semantic Table Example

```html
<table border="1">

    <caption>Student Marks</caption>

    <thead>
        <tr>
            <th>Name</th>
            <th>Marks</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Sofath</td>
            <td>95</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total Students</td>
            <td>1</td>
        </tr>
    </tfoot>

</table>
```

Note: `border` is useful for basic practice. CSS is preferred for styling real-world tables.

---

# 📝 DAY 5 – HTML FORMS

## 1. What is an HTML Form?

An HTML form is used to collect information from users.

Examples:
- Login forms.
- Registration forms.
- Contact forms.
- Feedback forms.
- Job application forms.

## 2. Form Syntax

```html
<form action="/submit" method="post">

    Form Elements

</form>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `action` | Specifies where form data is sent |
| `method` | Specifies how data is submitted |
| `name` | Identifies a form field |
| `id` | Uniquely identifies an element |

## 3. Input Tag

The `<input>` tag accepts user information.

```html
<form>

    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

</form>
```

## 4. Label Tag

The `<label>` tag provides a description for an input field.

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email">
```

The `for` attribute should match the input's `id`.

## 5. Textarea

Used to collect multiple lines of text.

```html
<textarea rows="5" cols="30">
</textarea>
```

## 6. Select and Option

Used to create dropdown lists.

```html
<select name="course">

    <option value="cse">CSE</option>
    <option value="aiml">AI & ML</option>
    <option value="ece">ECE</option>

</select>
```

## 7. Radio Buttons

Radio buttons allow users to select one option from a group.

```html
<input type="radio" name="gender" value="male">
Male

<input type="radio" name="gender" value="female">
Female
```

Both radio buttons share the same `name`.

## 8. Checkboxes

Checkboxes allow users to select multiple options.

```html
<input type="checkbox" name="skill" value="java">
Java

<input type="checkbox" name="skill" value="python">
Python
```

## 9. Submit and Reset Buttons

```html
<input type="submit" value="Submit">
<input type="reset" value="Reset">
```

---

# ⚡ DAY 6 – INPUT TYPES AND FORM ATTRIBUTES

## 1. Different Input Types

HTML provides several input types.

| Input Type | Purpose |
|---|---|
| `text` | Text input |
| `password` | Password input |
| `email` | Email input |
| `number` | Numeric input |
| `tel` | Telephone input |
| `date` | Date selection |
| `time` | Time selection |
| `radio` | Single selection |
| `checkbox` | Multiple selection |
| `file` | File upload |
| `color` | Color selection |
| `range` | Slider |
| `url` | Website URL |
| `search` | Search field |
| `hidden` | Hidden form value |
| `submit` | Submit form |
| `reset` | Reset form |
| `button` | General button |

## 2. Input Types Example

```html
<form>

    Name:
    <input type="text"><br><br>

    Password:
    <input type="password"><br><br>

    Email:
    <input type="email"><br><br>

    Age:
    <input type="number"><br><br>

    Date:
    <input type="date"><br><br>

    Time:
    <input type="time"><br><br>

    Upload:
    <input type="file"><br><br>

    Color:
    <input type="color"><br><br>

    Website:
    <input type="url"><br><br>

    <input type="submit">

</form>
```

## 3. Important Form Attributes

| Attribute | Purpose |
|---|---|
| `required` | Makes field mandatory |
| `placeholder` | Displays hint text |
| `value` | Sets initial value |
| `readonly` | Prevents editing |
| `disabled` | Disables input |
| `min` | Minimum value |
| `max` | Maximum value |
| `maxlength` | Maximum text length |
| `minlength` | Minimum text length |
| `multiple` | Allows multiple values/files |
| `checked` | Preselects checkbox/radio |
| `selected` | Preselects dropdown option |
| `autofocus` | Automatically focuses field |

## 4. Form Validation Example

```html
<form>

    <label>Name:</label>
    <input type="text"
           placeholder="Enter your name"
           required>

    <br><br>

    <label>Email:</label>
    <input type="email"
           placeholder="Enter your email"
           required>

    <br><br>

    <label>Age:</label>
    <input type="number"
           min="18"
           max="30">

    <br><br>

    <input type="submit" value="Register">

</form>
```

HTML validation provides basic input checks. Advanced validation and secure data processing require backend logic too.

## 5. GET vs POST

| GET | POST |
|---|---|
| Sends data through URL parameters | Sends data in request body |
| Commonly used to retrieve information | Commonly used to submit information |
| Parameters may appear in browser history | Data is not normally shown in the URL |
| Can be bookmarked | Cannot normally be bookmarked with submitted data |

Important: POST does not automatically provide security. Use HTTPS.

---

# 🏗️ DAY 7 – SEMANTIC HTML

## 1. What is Semantic HTML?

Semantic HTML means using HTML elements that clearly describe their meaning and purpose.

It helps:
- Search engines understand webpage content.
- Screen readers understand page structure.
- Developers maintain code easily.

## 2. Important Semantic Tags

| Tag | Purpose |
|---|---|
| `<header>` | Header section |
| `<nav>` | Navigation links |
| `<main>` | Main webpage content |
| `<section>` | Groups related content |
| `<article>` | Independent content |
| `<aside>` | Related sidebar content |
| `<footer>` | Footer section |
| `<figure>` | Groups media/content |
| `<figcaption>` | Caption for figure |

## 3. Semantic HTML Example

```html
<!DOCTYPE html>
<html>

<head>
    <title>My Website</title>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <main>

        <section id="home">
            <h2>Home</h2>
            <p>Welcome to my website.</p>
        </section>

        <section id="about">
            <h2>About</h2>
            <p>I am learning HTML.</p>
        </section>

        <article>
            <h2>My First Article</h2>
            <p>This is an article.</p>
        </article>

        <aside>
            <p>Related information.</p>
        </aside>

    </main>

    <footer>
        <p>Copyright &copy; 2026</p>
    </footer>

</body>

</html>
```

## 4. Semantic vs Non-Semantic Elements

| Semantic | Non-Semantic |
|---|---|
| header | div |
| nav | span |
| main | div |
| article | div |
| footer | div |
| section | div |

### Difference

- Semantic elements describe the meaning of content.
- Non-semantic elements do not describe the meaning of their content.

---

# 🎯 WEEK 1 IMPORTANT REVISION

## Important HTML Tags

| Category | Tags |
|---|---|
| Structure | html, head, body, title |
| Headings | h1 to h6 |
| Text | p, br, hr, pre |
| Formatting | b, strong, i, em, u, mark |
| Links | a |
| Images | img |
| Lists | ol, ul, li, dl, dt, dd |
| Tables | table, tr, th, td |
| Forms | form, input, label, textarea |
| Dropdown | select, option |
| Semantic | header, nav, main, section, article, footer |

## Important Concepts

1. HTML is a markup language.
2. HTML creates webpage structure.
3. HTML elements are represented using tags.
4. Attributes provide additional information about elements.
5. `<br>`, `<hr>`, `<img>` and `<input>` are void elements.
6. The `href` attribute specifies a link destination.
7. The `src` attribute specifies an image location.
8. The `alt` attribute provides alternative image text.
9. Tables organize data into rows and columns.
10. Forms collect user information.
11. GET and POST are HTTP methods.
12. Semantic HTML improves accessibility and content structure.

---

# 💻 WEEK 1 PRACTICAL PROJECTS

## PROJECT 1 – PERSONAL PROFILE PAGE

Requirements:
- Your name as the main heading.
- Your profile image.
- College and degree details.
- Skills using an unordered list.
- Education details using a table.
- Contact email using an anchor tag.

## PROJECT 2 – STUDENT REGISTRATION FORM

Requirements:
- Student name.
- Email.
- Password.
- Phone number.
- Date of birth.
- Gender using radio buttons.
- Skills using checkboxes.
- Course using dropdown.
- Address using textarea.
- Submit and reset buttons.

## PROJECT 3 – COLLEGE WEBSITE

Requirements:
- Header with college name.
- Navigation bar.
- About section.
- Courses section.
- Student information table.
- Contact information.
- Footer.

---

# 📅 WEEK 1 COMPLETION CHECKLIST

- [ ] Day 1 – HTML Fundamentals
- [ ] Day 2 – Text Formatting
- [ ] Day 3 – Links, Images and Lists
- [ ] Day 4 – HTML Tables
- [ ] Day 5 – HTML Forms
- [ ] Day 6 – Input Types and Attributes
- [ ] Day 7 – Semantic HTML
- [ ] Complete Personal Profile Page
- [ ] Complete Student Registration Form
- [ ] Complete College Website

---

🔥 **WEEK 1 FINAL GOAL**

By the end of this week, you should be able to create a complete structured webpage without copying a tutorial.

**NEXT WEEK: CSS – Cascading Style Sheets**

Learn how to make your HTML webpages beautiful, responsive and professional.

🚀 KEEP BUILDING. KEEP LEARNING. KEEP IMPROVING.
