Syntax guidance for Markdown files, widgets, wikis, and pull request comments
03/06/2018
13 minutes to read
VSTS | TFS 2018 | TFS 2017 | TFS 2015

Having the right guidance at the right time is critical to success. To support your team or contributors to your project, use markdown to add rich formatting, tables, and images to your project pages, readme files, dashboards, and pull request comments.

You can provide guidance to your team in these places using markdown:

Team project wiki (provisioned wiki)
Publish code as wiki
Add Markdown to a dashboard
Project vision page or Welcome pages
Repository Readme files
Pull request comments
In this topic you'll find some basic Markdown syntax guidance. You can use both common Markdown conventions and GitHub-flavored extensions.

Headers
Structure your comments using headers. Headers segment longer comments, making them easier to read.

Start a line with a hash character # to set a heading. Organize your remarks with subheadings by starting a line with additional hash characters, for example ####. Up to six levels of headings are supported.

Example:


Copy
# This is a H1 header
## This is a H2 header
### This is a H3 header
#### This is a H4 header
##### This is a H5 header
Result:

Web portal, Headers 1 through 5

Paragraphs and line breaks
Make your text easier to read by breaking it up with paragraphs or line breaks.

In pull request comments, press Enter to insert a line break and begin text on a new line.

While in a Markdown file, wiki, or widget, enter two spaces prior to the line break to begin a new paragraph, or enter two line breaks consecutively to begin a new paragraph.

In pull request comments and the wiki, press Enter to insert a line break and begin text on a new line.

In a Markdown file or widget, enter two spaces prior to the line break to begin a new paragraph, or enter two line breaks consecutively to begin a new paragraph.

Example - pull request comment:

Add lines between your text with the Enter key.
This spaces your text better and makes it easier to read.
Result:
Add lines between your text with the Enter key.
This spaces your text better and makes it easier to read.

Example - markdown file or widget:

Add two spaces prior to the end of the line.(space, space)     
This adds space in between paragraphs.
Result:
Add two spaces prior to the end of the line.

This adds space in between paragraphs.

Quotes
Quote previous comments or text to set context for your comment or text.

Quote single lines of text be putting a > before the text. Use multiple > characters to nest quoted text. Quote blocks of lines of text by using the same level of > across multiple lines.

Example:

> Single line quote
>> Nested    
>> multiple line
>> quote
Result:

quoting in markdown

Horizontal rules
Add a horizontal rule by adding a new line that's just a series of dashes ---. There must be a blank line above the line containing the ---.

Example:

above
 
----
below
Result:

above

below

Lists
Organize related items with lists. You can add ordered lists with numbers, or unordered lists with just bullets.

Ordered lists start with a number followed by a period for each list item. Unordered lists start with a -. Begin each list item on a new line. In a Markdown file or widget, enter two spaces prior to the line break to begin a new paragraph, or enter two line breaks consecutively to begin a new paragraph.

Ordered or numbered lists
Example:


Copy
0. First item.
0. Second item.
0. Third item.
Result:

First item.
Second item.
Third item.
Bullet lists
Example:

- Item 1
- Item 2
- Item 3
Result:

Item 1
Item 2
Item 3
Nested lists
Example:

1. First item.
   - Item 1
   - Item 2
   - Item 3
1. Second item.
   - Nested item 1
   - Nested item 2
   - Nested item 3 
Result:

First item.
Item 1
Item 2
Item 3
Second item.
Nested item 1
Nested item 2
Nested item 3
Links
In pull request comments and wikis, HTTP and HTTPS URLs are automatically formatted as links. Also, within pull requests, you can link to work items by typing the # key and a work item ID, and then choosing the work item from the list.

You can escape auto suggestion of work items by prefixing # with a backslash (\). E.g. This can be useful if you want to use # for color hex codes.

In markdown files and widgets, you can set text hyperlinks for your URL using the standard markdown link syntax:


Copy
[Link Text](Link URL)
When linking to another Markdown page in the same Git or TFVC repository, the link target can be a relative path or an absolute path in the repository.

Supported links for Welcome pages:

Relative path: [text to display](./target.md)
Absolute path in Git: [text to display](/folder/target.md)
Absolute path in TFVC: [text to display]($/project/folder/target.md)
URL: [text to display](http://address.com)
Supported links for Markdown widget:

URL: [text to display](http://address.com)
Supported links for Wiki:
Absolute path of Wiki pages: [text to display](/parent-page/child-page)
URL: [text to display](http://address.com)
Note

Links to documents on file shares using file:// are not supported on VSTS or TFS 2017.1 and later versions. This restriction has been implemented for security purposes.

For information on how to specify relative links from a Welcome page or Markdown widget, see Source control relative links.

Example:

[C# language reference](https://msdn.microsoft.com/en-us/library/618ayhy6.aspx)
Result:

C# language reference


Link to work items from a Wiki page
Simply enter the pound sign (#) and enter a work item ID.


Source control relative links
Links to source control files are interpreted differently depending on whether you specify them in a Welcome page or a Markdown widget. The system interprets relative links as follows:

Welcome page: relative to the root of the source control repository in which the welcome page exists
Markdown widget: relative to the team project collection URL base.
For example:

Welcome page	Markdown widget equivalent
/BuildTemplates/AzureContinuousDeploy.11.xaml	/DefaultCollection/Fabrikam Fiber/_versionControl#path=$/Tfvc Welcome/BuildTemplates/AzureContinuousDeploy.11.xaml
./page-2.md	/DefaultCollection/Fabrikam Fiber/_versionControl#path=$/Tfvc Welcome/page-2.md
Anchor links
Within Markdown files, anchor IDs are assigned to all headings when rendered as HTML. The ID is the heading text, with the spaces replaced by dashes (-) and all lower case.

Example:

###Link to a heading in the page

Result:

The syntax for an anchor link to a section...

[Link to a heading in the page](#link-to-a-heading-in-the-page)

The ID is all lower case, and the link is case sensitive, so be sure to use lower case, even though the heading itself uses upper case.

You can also reference headings within another Markdown file:

[text to display](./target.md#heading-id)  

In wiki, you can also reference heading in another page:

[text to display](/page-name#section-name)

Images
Add images and animated GIFs to your pull request comments, markdown files, or wiki pages to highlight issues or just to liven the discussion.

Use the following syntax to add an image:

![Text](URL)
The text in the brackets describes the image being linked and the URL points to the image location.
Example:

![Let's use this flow for the login experience](http://dev.fabrikam.net/images/uxflow.png)

Result:

Sample flowchart with three items

The path to the image file can be a relative path or the absolute path in Git or TVFC, just like the path to another Markdown file in a link.

Relative path:
![Image alt text](./image.png)
Absolute path in Git:
![Image alt text](/_img/markdown-guidance/image.png)
Absolute path in TFVC:
![Image alt text]($/project/folder/_img/markdown-guidance/image.png)
Resize image:
![Image alt text]($/project/folder/_img/markdown-guidance/image.png =WIDTHxHEIGHT)
Note

Feature availability: The syntax to support image resizing is only supported in pull requests and the Wiki.

Tables
Organize structured data with tables. Tables are especially useful for describing function parameters, object methods, and other data that has a clear name to description mapping.

Place each table row on its own line
Separate table cells using the pipe character |
The first two lines of a table set the column headers and the alignment of elements in the table
Use colons (:) when dividing the header and body of tables to specify column alignment (left, center, right)
To start a new line, use the HTML break tag (<br/>) (Works within a Wiki but not elsewhere)
Make sure to end each row with a CR or LF.
Example:

| Heading 1 | Heading 2 | Heading 3 |  
|-----------|:-----------:|-----------:|  
| Cell A1 | Cell A2 | Cell A3 |  
| Cell B1 | Cell B2 | Cell B3
second line of text |  

Result:

Heading 1	Heading 2	Heading 3
Cell A1	Cell A2	Cell A3
Cell B1	Cell B2	Cell B3
second line of text
Checklist or task list in pull requests or markdown
Lightweight task lists are a great way to track progress on a list of todos as either a pull request creator or reviewer in the description or a single, consolidated comment. Click the Markdown toolbar to get started or apply the format to selected text.

You can Use [ ] or [x] to support checklists. You need to precede the checklist with either -<space> or 1.<space> (any numeral).

Example - Apply the task list markdown to a higlighted list

Apply markdown task list format to a highlighted list in a PR

Once you’ve added a task list, you can simply check the boxes to mark items as completed. These are expressed and stored within the comment as [ ] and [x] in Markdown.

Apply markdown task list format to a highlighted list in a PR

Example - Format a list as a task list

- [ ] A  
- [ ] B  
- [ ] C  
- [x] A  
- [x] B  
- [x] C  


Result:

Checklists

Note

A checklist within a table cell isn't supported.

Emphasis (bold, italics, strikethrough)
You can emphasize text by applying bold, italics, or strikethrough to characters:

To apply italics: surround the text with an asterisk * or underscore _
To apply bold: surround the text with double asterisks **.
To apply strikethrough: surround the text with double tilde characters ~~.
Combine these elements to apply multiple emphasis to text.

Note

There is no markdown syntax that supports underlining text. Within a wiki page, you can use the HTML <u> tag to generate underlined text. For example, <u>underlined text</u> will yield underlined text`.

Example:

Use _emphasis_ in comments to express **strong** opinions and point out ~~corrections~~ 
**_Bold, italizied text_**  
**~~Bold, strike-through text~~**

Result:
Use emphasis in comments to express strong opinions and point out corrections
Bold, italizied text
Bold, strike-through text

Code highlighting
Highlight suggested code segments using code highlight blocks. To indicate a span of code, wrap it with three backtick quotes (```) on a new line at both the start and end of the block. To indicate code inline, wrap it with one backtick quote (`).

Example:

```
$ sudo npm install vsoagent-installer -g  
```

Result:


Copy
$ sudo npm install vsoagent-installer -g

+Example: + +

+To install the Microsoft VSTS Cross Platform Build & Release Agent, run the following: `$ sudo npm install vsoagent-installer -g`.
+
+
+Result: +To install the Microsoft VSTS Cross Platform Build & Release Agent run the following: $ sudo npm install vsoagent-installer.

Within a markdown file, text with four spaces at the beginning of the line automatically converts to a code block.

Set a language identifier for the code block to enable syntax highlighting for any of the supported languages.

``` language
code
```

Additional examples:

``` js
const count = records.length;
```
JavaScript

Copy
const count = records.length;


``` csharp
Console.WriteLine("Hello, World!");
```
C#

Copy
Console.WriteLine("Hello, World!");
Emoji
In pull request comments and wiki pages, you can use emojis to add character and react to comments in the request. Type in what you're feeling surrounded by : characters to get a matching emoji in your text. The full set of emojis are supported.

Example:

:smile:
:angry:

Result:

Emojis in markdown

To escape emojis, enclose them using the ` character.

Example:

`:smile:` `:)` `:angry:`
Result:

:smile: :) :angry:

Ignore or escape markdown syntax to enter specific or literal characters
Syntax	Example/notes
To insert one of the following characters, prefix with a backslash:

\ backslash

` backtick

_ underscore

{} curly braces

[] square brackets

() parentheses

# hash mark

+ plus sign

- minus sign (hyphen)

. dot

! exclamation mark

Some examples on inserting special characters
Enter \\ to get \

Enter \_ to get _

Enter \# to get #

Enter \( to get (

Enter \. to get .

Enter \! to get !


Attachments
In pull request comments and wiki pages, you can attach files to illustrate your point or to give more detailed reasoning behind your suggestions. To attach a file, drag and drop it into the comment field or wiki page edit experience. You can also select the paper-clip icon in the upper-right of the comment box or the format pane in wiki page.

Web portal, Pull Request, Attach files via drag and drop i

If you have an image in your clipboard, you can paste it from the clipboard into the comment box or wiki page and it will render directly into your comment or wiki page.

Attachments support the following file formats:

Type	File formats
Code	CS (.cs), Extensible Markup Language (.xml), JavaScript Object Notation (.json), Layer (.lyr), Windows PowerShell script (.ps1), Roshal Archive (.rar), Remote Desktop Connection (.rdp), Structured Query Language (.sql)
Compressed files	ZIP (.zip) and GZIP (.gz)
Documents	Markdown (.md), Microsoft Office Message (.msg), Microsoft Project (.mpp), Word (.doc and .docx), Excel (.xls, .xlsx and .csv), and Powerpoint (.ppt and .pptx), text files (.txt), and PDFs (.pdf)
Images	PNG (.png), GIF (.gif), JPEG (both .jpeg and .jpg)
Visio	VSD (.vsd and .vsdx)
Video	MOV (.mov), MP4 (.mp4)
Attaching non-image files creates a link to the file in your comment. Update the description text between the brackets to change the text displayed in the link. Attached image files render directly into your comment or wiki pages.

Once you save or update a comment or wiki page with an attachment, you can see the attached image(s) and can select links to download attached files.


HTML Tags
In wiki pages, you can also create rich content using HTML tags.

Example - Embedded video

HTML

Copy

<video src="path of the video file" width=400 controls>
</video>

**For example: **

HTML

Copy
<video src="https://sec.ch9.ms/ch9/7247/7c8ddc1a-348b-4ba9-ab61-51fded6e7247/vstswiki_high.mp4" width=400 controls>
</video>
Or,

HTML

Copy
<video src="_media/vstswiki_mid.mp4" width=400 controls>
</video>

Result: 

Example - Rich text format

HTML

Copy

<p>This text needs to <del>strikethrough</del> <ins>since it is redundant</ins>!</p>
<p><tt>This text is teletype text.</tt></p>
<font color="blue">Colored text</font>
<center>This text will be center-aligned.</center>
<p>This text contains <sup>superscript</sup> text.</p> 
<p>This text contains <sub>subscript</sub> text.</p>
<p>The project status is <span style="color:green;font-weight:bold">GREEN</span> even though the bug count / developer may be in <span style="color:red;font-weight:bold">red.</span> - Capability of span
<p><small>Disclaimer: Wiki also supports showing small text</small></p>
<p><big>Bigger text</big></p> 

Result:

This text needs to strikethrough since it is redundant!

This text is teletype text.

Colored text
This text will be center-aligned.
This text contains superscript text.

This text contains subscript text.

The project status is GREEN even though the bug count / developer may be in red. - Capability of span

Disclaimer: Wiki also supports showing small text

Bigger text


Mathematical notation and characters
Both inline and block KaTeX notation is supported in wiki pages and pull requests. This includes inserting symbols, Greek letters, mathematical operators, powers and indices, fractions and binomials, and other KaTeX supported elements.

To include mathematical notation, surround the mathematical notation with a $ sign, for inline, and $$ for block, as shown in the following examples:

Example: Greek characters
KaTeX

Copy
$
\alpha, \beta, \gamma, \delta, \epsilon, \zeta, \eta, \theta, \kappa, \lambda, \mu, \nu, \omicron, \pi, \rho, \sigma, \tau, \upsilon, \phi, ...   
$  


$\Gamma,  \Delta,  \Theta, \Lambda, \Xi, \Pi, \Sigma, \Upsilon, \Phi, \Psi, \Omega$ 
Result:

Greek letters

Example: Algebraic notation
KaTeX

Copy
Area of a circle is $\pi r^2$

And, the area of a triangle is: 

$$
A_{triangle}=\frac{1}{2}({b}\cdot{h}) 
$$
Result:

Algebraic notation

Example: Sums and Integrals
KaTeX

Copy

$$
\sum_{i=1}^{10} t_i
$$


$$
\int_0^\infty \mathrm{e}^{-x}\,\mathrm{d}x
$$
     
Result:

Greek letters

Related articles
Project vision page or Welcome pages
Readme files
Pull requests
Markdown widget
Dashboards
Widget catalog
Wiki