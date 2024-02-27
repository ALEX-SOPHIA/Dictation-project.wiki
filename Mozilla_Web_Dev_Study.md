# Dealing with files

## Naming rule

1. Name folders and files completely in lowercase with no spaces

Reason: Many computers, particularly web servers, are case-sensitive. Browsers, web servers, and programming languages do not handle spaces consistently. 
[Reason](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/Dealing_with_files#:~:text=spaces.%20This%20is-,because,-%3A)

2. It's better to separate words with hyphens(-), rather than underscores(_). 

### Summary

It is best to get into the habit of writing your folder and file names in lowercase with no spaces and with words separated by hyphens.

# HTML basics

## Punctuation Table

|punctuation|calling|
|----|----|
|< >|opening and closing "angle brackets"|
|/|forward slash|
|=|equal sign|
|""|quotation marks|
|:|colon|
|;|semicolon|
|{}|curly braces|
|,|commas|
|``|backtick character ('><' key in the left bottom corner)|
|()|parentheses|




## Element
1. Closing tage is the same as the opening tag, except that it includes a forward slash "/" before the element name. 

## "Class" attribute 
The "Class" attribute allows you to give the element a non-unique identifier that can be used to target it with style information and other things. And any other elements can be with the same "class" value.

我的理解就是如果一个element包含了class attribute则说明为这个element指定了某个类别. 比如这个类别可能是CSS里定义的字体颜色等等.

## Bold font in HTML

If you wanted to state that our cat is **very** grumpy, we could wrap the word "very" in a \<strong> element, which means that the word is to be strongly emphasized:

`<p> My cat is <strong>very</strong> grumpy. </p>`

## Void elements
Some elements have no content and are called ** void elements **. Take <img> element as an example:
<img width="805" alt="image" src="https://github.com/ALEX-SOPHIA/Alex.github.io/assets/156507224/e5312f22-75e3-40f3-97d2-9dacf06f006c">

For void elements, there is no closing tag </img>, instead, it uses only one forward slash "/" in the same tag.

<meta ... /> is another void element.

<img width="955" alt="image" src="https://github.com/ALEX-SOPHIA/Alex.github.io/assets/156507224/4122fbde-0c17-4eb3-b75b-842a98ae413f">

## HTML comment

Anything in HTML between \<!-- .......--> is an HTML comment.

## HTML invokes related CSS

<img width="749" alt="image" src="https://github.com/ALEX-SOPHIA/Alex.github.io/assets/156507224/0aa5b4b5-3352-46a8-af56-af3e54d86056">

# CSS basics

## ruleset

In CSS, the whole structure is called a **ruleset**, similar with **element** in HTML.

## except = apart from ≠ in addition to

<img width="992" alt="image" src="https://github.com/ALEX-SOPHIA/Alex.github.io/assets/156507224/cd22545a-39dc-4fa1-a564-c164af4dc91f">

<img width="963" alt="image" src="https://github.com/ALEX-SOPHIA/Alex.github.io/assets/156507224/166259e3-3b14-45eb-9ace-9a7bd13c6729">

# CSS Comment

Anything in CSS between \/* ... */ is a CSS comment.
