## HTML Style Guide
- Name HTML file based on the page name. All the HTML files must end with an extension of  '.html'
- Use indentation correctly to align lines 
- List attributes in order for each tag (type, id, class, name, value, etc)
- Put descriptive ids for each tag unless you have a good reason to not include it
- Keep styling out of .html files
  - use 4-space indentation
  - use double quotes instead of single quotes
  - don't include whitespace around '=' sign
  - in order to pass the linter test, you must satisfy the rules below
    - should have <title> tag inside of \<head\> tag and give a title value inside.
      > \<head\>\<title\>title name\</title\>\</head\>
    - avoid using inline script
      > \<img src="test.gif"\> // considered violation
    - avoid using inline style
      > \<div style="color:red"\>\</div\> // considered violation
    - set lang attribute of \<html\> tag
      > \<html lang="en"\>\</html\>
    - tags must be paired
      > \<ul\>\<li\>\</li\>\</ul\>
    - Id and class value must use dash instead of using underline or hump
      > \<div id="aaa-bbb"\> // valid \
      > \<div id="aaa_bbb"\> // invalid \
      > \<div id="aaaBbb"\> // invalid
    - Id value should be unique
      > \<div id="id1"\>\</div\>\<div id="id1"\>\</div\> // considered violation
    - put DOCTYPE first before any line
      > \<!DOCTYPE html\> \
      > \<html\>\</html\>
    - tag name and attribute name must be lowercase
      > \<IMG SRC = "test.jpg"\>\</IMG\> // considered violation

## CSS Style Guide
- Name CSS files with their corresponding components. They must end with an extension of '.css' or '.scss'.
  - i.e. `daily-log.css`, `home-screen.css`
- In order to pass the linter test, you must satisfy the rules below
  - use 4-space indentation
  - there must always be a newline after the semicolon in the declaration block
<img src="https://i.ibb.co/9vjxTfG/Screenshot-258.png" alt="css-style-guide-1" style="height: 150px; width:150px;"/>
  
  - there must always be an empty line before multi-line rules
<img src="https://i.ibb.co/GsnjfLc/Screenshot-265.png" alt="css-style-guide-2" style="height: 150px; width:150px;"/>

  - there must always be a single space after the colon
<img src="https://i.ibb.co/9gkzB8G/Screenshot-262.png" alt="css-style-guide-3" style="height: 150px; width:150px;"/>

  - properties must be lowercase
<img src="https://i.ibb.co/PcXKhYB/Screenshot-264.png" alt="css-style-guide-4" style="height: 150px; width:150px;"/>

  - hexadecimal values for colors must be lowercase
<img src="https://i.ibb.co/jfMLBDX/Screenshot-268.png" alt="css-style-guide-5" style="height: 150px; width:150px;"/>

## JavaScript Style Guide



### Notes
Check out the official workflow guidelines to understand how we're enforcing these styles.