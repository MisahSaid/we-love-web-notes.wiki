Een samenvatting van een simpele artikel hoe je beter CSS kunt schrijven. 

## 1. DRY
DRY = Don't Repeat Yourself. DRY is there to avoid or reduce repetition as much as possible. 

Example:

```js
.primary-button {
  background: blue;
  color: white;
  border-radius: 5px;
  padding: 10px 20px;
  text-align: center;
  font-size: 16px;
}

.form-button {
  background: green;
  color: white;
  border-radius: 5px;
  padding: 10px 20px;
  text-align: center;
  font-size: 16px;
}

.cancel-button {
  background: red;
  color: white;
  border-radius: 5px;
  padding: 10px 20px;
  text-align: center;
  font-size: 16px;
}
```

But when using DRY it should look like this:
```js
.button {
  color: white;
  border-radius: 5px;
  padding: 10px 20px;
  text-align: center;
  font-size: 16px;
}

.primary-button {
  background: blue;
}

.form-button {
  background: green;
}

.cancel-button {
  background: red;
}
```

## 2. Naming 
The name of a selector should be **self-descriptive and readable**

So unclear or bad naming would be:
```js
// BAD NAMING

.p {
  // Rules
}

.myFirstForm {
  // Rules
}
```

Why? Because <p> is an HTML tag and stands for paragraph, but it doesn't tell us anything, naming something like "my FirstForm, and every other not logic name should not be used. 

Therefor try this instead:
```js
// GOOD NAMING

.article-paragraph {
  // Rules
}

.contact-form {
  // Rules
}
```

## 3. Don't Use Inline-Styles
(speaks for itself)

## 4. Avoid the !important tag
(not relevant at the moment)

## 5. Use a Preprocessor
(not relevant at the moment)

## 6. Use Shorthands
You can write code simply by using shorthands, this reduces lines of rules. 

Example without shorthands:
```js
.article-container {
  padding-top: 10px;
  padding-bottom: 20px;
  padding-left: 15px;
  padding-right: 15px;
  margin-top: 10px;
  margin-bottom: 10px;
  margin-left: 15px;
  margin-right: 15px;
  border-width: 1px;
  border-style: solid:
  border-color: black;
}
```

Example using shorthands:
```js
.article-container {
  padding: 10px 15px 20px 15px;
  margin: 10px 15px;
  border: 1px solid black;
}
```

## 7. Add Comments When Necessary
Using comments makes reading the code easier (for others and yourself when for example reading it later on).

But don't over do it! Only use when needed. 

Source: https://www.freecodecamp.org/news/7-important-tips-for-writing-better-css/
Extra information regarding shorthands: https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties