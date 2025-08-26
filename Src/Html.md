(// when the code is executed we got the output)
**HTML**
-------
(20.11.24)
----------
 **WEBSITE**
-------------
--> Website is a Collection of Web pages.
--> or website a collection of information.

 **WEBPAGE**
--------------
=> web Pages is a group of html elements.
=> Elements nothing but para,heading,button,img,hyperlink,table,textbox,password,radio,audio,video,etc......
=> Using html tags we can create these elements.
      ->  c prog => op
      ->  html program =>operate(webpage).

collection of website = WWW
=> WWW Is a Collection of websites.
=> WWW represent group of interconnected servers.
=> Gen server,db server,file server,mail server,dns server.
----------------------------------------------------------------
=> General server-> Source code is available in General Server.
=> Db server-> It maintains database .
=> File server(file trasnsaction server)->it maintaining downloading & Uploading .

Internet/web- (WWWC)W3C-management team of World wide web Consortium.

**Types of Web page**
======================
(1) Static web Page 
--------------------
=> it always displaying the same information ,means its not updating information automatically.

(2) Dynamic web Page 
-------------------
=> it always changing the information automatically.

  21.11.24
-------------
W3C
====
   -> The world web consortium (w3c) is an international organization where member organizations,a full time staff 
      and the public work together "devlop web standards".
   -> Founded in 1994 by "Tim Berners-Lee".
   -> Father of web Is "Tim bereners lee also".
   -> He designed the web in 1989 & Publicaly used in 1990.
   -> HTTP,HTML,Integration of server and www architecture is also devlop by the same person only.(Individually).

   HTML
 --------
 **INTRODUCTION**
-------------------
  1> Html was invented by "Tim Berners Lee" in the year of "1993-dec".
         -> htm also accepting During saving a file according to operating system.

  2> Html is subset of which lang ?
   ->SGML.
    Html is devloped based on which architech ?
   ->SGML. 

  3> Html is not pl, its markup language,markup represent tag,html is a tag-oriented programming.
  4> Html is used to design "static webpages" .
    ->By using Api/backtech we add some modification on html pages.
  5> Html is a open source software & freeware.

  6> Html is not case In-Senstive (no case Restriction).
     -> <button> </button>,<BUTTON> </BUTTON>, <butTon> </BUTon>.

  7> its an error free programme ,its error free programme ,expect while working URL,URI.
  8> No need of downloading any Software for working  with  html.
  9> Its Interpreter  oriented programming & line-by-line execution & line-by-line translation.
  10> Browser is responsible for translation code & Execution code .

   **Tag (22.11.24)**
  ---------------------
    ->tag is a predefined program,program is set of instructions.
    ->these instructions are followed by browsers and product output .
    -> tag is an english word,it should be enclosed within angular bracket ( < > ).
              Ex-: <html> , <h1> , <button> 
   **Types**
  ------------
  (1)  Paired Tags
     ----------------- 
         ->pair means open tags & Close tag
            Syn: 
          -------
            -> <tag> ... </tag>
                (o)       ( c )
           Ex-: <p>.......</p>
                <h1>.....</h1>
                <table>....</table>
                <li>....</li>

  (2)  Unpaired Tags
     ----------------
      -> Unpair means only open/close tag.
           Syn:- <tag> or <tag/>
      -> Every Unpaired are self closed .   
      -> All unpaired tags are void tags.
           -> <link/> or <link>
           -> <meta/> or <meta>
           -> <hr/> or  <hr>
           -> <br/> or <br>
           -> <input/> or <input>

   *demo on html*
   ---------------
   <DOCTYPE html>
   <html lang="en">
   <head>
   </head>
   <body>
    return "Welcome to the web World"
   </body>
   </html>
    -> As per w3c norms every web devlopers should follow the below given structure .

     Demo                                     3 parts 
  <!DOCTYPE html>                            1.Version sec
   <html lang="en">                          2.head sec
    <head>                                   3.body sec
   </head>
   <body>
     Welcome to The Web World&#128525;
   </body>
   </html>
         
**Version Sec**
----------------
-> html4               html5
   <frame>             
   <frameset>    
->doc type is used to specify which version we are using while devloping web page(to browser) .
-> Syn:
----------
<!DOCTYPE html url>
<!DOCTYPE html> => The browser use the latest version or newer version.

  Head section
--------------------
-> it contains web page setting s/cpnfigurations
     Ex-:<title>,<link>,<base>,<style>,<script> & <meta> tags.

  Body section
 ---------------
 it contains web page desining code 
  Ex-:<p>,<br>,<h1>,<img>,<input>,<a>,<div>,<table>,<button>,<spam>,<strong> .....

  <html lang="en"> <= page designing starts here & giving language changing option.
                   language ="english".
   </html> <= page designing ends here .  

Comment
---------
Syn:
-----
<!--comment(s)--> for Single line & Multiline Comment.

**Heading Tags**
-----------------
->html provides 6 heading tags, those are h1(31.6px size with bold letter),
h2(26 px with bold letter)
h3(26 px with bold letter)
h4(26 px with bold letter)
h5(26 px with bold letter)
h6(26 px with bold letter)tags.
-> heading tags are used to print the data in heading format with different sizes.
-> Paired Tags & block level.
         Syn-:
               <h1> data </h1>
               <h2> data </h2>
               <h3> data </h3>

**P Tag**
----------
->paragraph 
->p tag is used to print group of lines of Text.
-> it is also paired tag and block level tag 
   Syn
  -----
  <p>text</p>

   Br Tag
  --------
  -> break line 
  -> Br used to move cursor to begining of next line.
  -> Unpaired 
       Syn-:
      ------
      <br> or <br/>

 **Html entities**
-------------------
-> Entity nothing but a special cherecters.
->special charecters are used to print symbols along with text.
-> we just need to write the proper spelling of that charecters then browser automatically add the special symbol.
-> syn
  ------- 
  &word;
  &frac12; &divide; &pound;

**25.11.2024**
-------------

<br> - Line break
<b> css </b> - bold
<em> javascript </em> - Italic(Emphasize - Bending)
<i> bootstrap </i> -Italic
<ins> Angular </ins> - Prints with Under line
<u> React </u> - UnderLine
<br>
<del>j Query </del> - Delete
<s>Ajax </s> - Striking

<Strong> - Prints Text in Bold Letter.
<p> - Prints in single line(paragraph tag)
<h2>- Text size Enhanced and Prints in single line

    26.11.2024
-------------------
<sub> - subscript
------------------
 Ex
----
______________________________
------------------------------
------------------------------
middle line - actual line(below the line)
if print something over middle line Called Super Script.
Ex-:
----
<br>
H<sub>2</sub>SO<sub>4</sub>
<br>
(a+b)<sup>2</sup> = a<sup>2</sup> + b<sup>2</sup>
<br>

 **Mark Tag**
--------------
<mark>-:Marking of the text(Text highlightation) 
by default it is yellow color
<mark>Debitosh</mark>

**Span Tag**
------------
-> it representing a piece of Text(Data).
-> Representing Particular sentence from Paragraph.

-> 3 Scenarios 
   ------------
1.Continuation of text without breking the line.
2.Used for Special symbol(like (*) is compulsory for the specific field need to be fill) Manadatory 
3.Error Message
4.Span with Css support the displayed "Error message" in Red Color.
5.Span always required Css.
6.without css it prints Black color as regularly.

 **Pre tag**
-------------
-> Used For pre formatted text.
-> It printed as it is how we design the text also print like this. like Editing.
-> We Modify as per our wish it also displayed like this .


**SEMANTIC**                                                                               **Non SEMANTIC**
-------------                                                                               ----------------
-> Semantic Means Systematically Designed Things .                                      -> Non Systematic
-> User freindly,Search Engine Freindly tags.                                           -> NO
-> Summary,details,figure (Tags)                                                        -> a - anchor Tag For generating hyper Link.
-> html4 & html5 are Called Semantics                                                   -> html1 to html3 are non-Semantics.                                 
-> (Strong , em , insert , delet)-> from <html4> , mark(html5).                                                                                                                                                                                         
-> These 4 tags are Outdated\deprecated(b,i,u,s,x).                                     
-> Frame & FrameSet => Deleted .                                                         

**Editor**
-----------
Intemediate level Ediotor.
--------------------------
notepad++,editplus,textpad

**Higherlevel IDE**
-------------------
Vs Code,Eclipse, netBeans,sublime,atom.

  27.11.24
-----------
   **Nesting Tags < Combination of Tags >**
 ------------------------------------------
-> Which is root tag for all Html element ?
-> Which is base tag for all Html element ?

http:// bit.ly/J39DN26

**title tag**
------------
-> used to set title for webpage (its displaying in tab) as per our webpage Count we can add that much no of title tags .
->its a repetated process .
-> titles separate for every page
-> 1 page : 1 title.
-> its paired tag.
-> Title tag Should be  used within the "head" Section.

Syn-:
=====
<title> text <title>

<link tag>
----------
-> One of the pupose of link tag is used to set icon / logo .
-> web site : 1 logo 
-> Unpaired tag
-> link tag should be used with "Head " section.

 Syn
======
-> <link rel = "icon" href = "filename"/>
    relative => icon ,stylesheet
    href -> Hyper Reference.(adress of image)
    format-:png,jpg,bmp,ico,svg,webp,jfif.
    ->always use shorter title insted of lengthy title.

      img tag
    ------------
    ->img tag is used to display images on web page .
    -> its unpaired & inline.

      Syn
    ======
    -> <img src="  ">

     28.11.24
    ==========
     Tag
    -----
    -> Tag indicate which task you want to perform.
    -> Print data and image/audio/video/table
     Attribute
    -----------
    -> Attribute indicate how to perform task.
    -> Settings of data / image.

    cont-width*25/100
    1000px*0.25 = 250px
    1500px*0.25 = 350 px
    800px*0.25 = 200 px
    Responsive Design

    ->Every browser displayed the default green  image if actual image not displayed
    -> Inline tags have some Restriction(width ,height not supported only graphical content Supported)
    -> alt - Alternative

    a tag
    ----
    -> Anchor tag is used to create hyper links.
    -> Hyperlinks are used to move from one page to another page(Navigation).

    Divison Tag 3/12/2024
  -------------------------
  -> it is a Container. 
  -> Div is used to group of Elements.
  -> its block & Paired.
  -> its parent/main tag for all other elements.
  
  Syn
-------
<div>
   data/elements
</div>

Advantage
=========
-> Easy Maintenance, also Simplifying the code.
-> Effective Designing.

 4.12.24
---------
->transform: scale(0.8) decreasing ; increasing 1.1 ;

 **Tables**
------------
-> Representing data in para, points,row & col;
-> table -> Table tag used to draw a table , table is group of rows.
-> tr tag -> used to draw rows,table rows(tr), row is a group of coloumns.
-> th tag -> table heading (th) used to set coloumn headings.
-> td tag -> table data (td ) used to print the data within the coloumn.

**Caption**
------------
-> Used to set main heading of table .
              + (html4 new tags)
-> t head => table head ,used to represent table header.
-> t body => table body ,used to represent body of the table .
-> t foot => used to represent footer of table .          

   6.12.24
 --------------
 -> User Interfaces

  **Input Tag**
 ----------------
 -> input tag is used to create input Elements.
 -> input elements are used to accept the data from users(runtime values).
 -> its unpaired & inline.

  Syn
 -----
 <input type ="text" Placeholder="Example">

**Types of input Element**
---------------------------
text box,password,number,reset,submit,image,checkbox,radio,date,time,email,url,file,color...

By using id js/Rjs collecting the values and store it in database
let x = x1.value (id.value) (Bring the data & use in the program)
->we can directly access it through browser because js is also a part of browser.

-> Both are Takes the Value what entered in textbox .

Backend devloper  uses "name" to do the same (java,.net)
String st = request.getParameter("x2").

**Placeholder**
----------------
-> Conveying data to user means what we entered in text box .

**label**
---------
-> label work is also Same like placeholder but displayed outsied box.
-> label & placeholder printing some value before output like print & Scanf.

**maxLength**
-------------
-> Decide the maximum length as per Requirement(Control the data  limit).

**Required attribute**
-----------------------
-> Refered to this field is mandatory . * is not Compulsory only required Attribute is enough to define that this field is manadtory.
->f or user convinience we use *;
 **Read only Attribute**
------------------------
-> Restrict the user for modifying the data .
-> only modified by programmer .
-> To set default Value.
-> User interference not available .

-> if we want user to modify then only value attribute is enough cause required attribute restrict the user to modify .
-> The default location of cursor is at tab but not visible (out side of page).

 **Autofocus**
---------------
->By using autofocus attribute we can adjust the cursor position.

 **Password**
---------------
-> Password field are used take the input(data) in secrecy mode.
-> by default dots are come during typing .

**for attribute**
-------------------
-> for inside we have to write the id only.
-> Existing of Cursor .when ever id is matching it comes to that box .
-> whose id we are meintoning in for we jumping into that box when we clicking on level.
-> Introduced in html 5 version.

**Number attribute**
---------------------
-> for taking only number input.
-> +, - , . and  alphabet E(exponent) allowed, full stop also allowed.
-> Speciality  of the box is it have a number scrollling upto positive infinity(up button).
-> Down button upto +ve infinity .

 10.12.24
------------
-> **Radio button**
----------------------
-> Multiple option available but we have to choose one Radio button used there .
some of the cases we are restricting user to choose one option Radio button is also used there 

 **file attribute**
-----------------------
-> Dont have any limit to uploading any type of  document .
-> for uploading multiple file we use (multiple ) attribute it may 1000 .
-> By using file attribute we can use single file as well as multiple there is no restriction.
-> By using (Accept) attribute we can set which type file a user can  upload,
   there is no limitation it can accept multiple file format and Every file separated by Comma(,) .
 **Text area**
----------------
-> to create multiline textbox.
-> ex-chatbox,comments,feedback,adress,delivery instruction.
-> paired and inline .
-> Syn
   ----
   -> <textarea></textarea>
   -> Default size is 2 row X 2 coloumn.
   -> For accessing data from html through javascript we use Event listeners Onchange,oninput.

**Select & Option Tag**
------------------------
-> Select is parent & Option is child .
-> Both are used to create drop down elements .
-> state, city , coll, branch , year .
-> Both are Paired tag.
-> Select tag is inline tag & Option is block level .
   Syn
 -------
-> <Select>
        <option> text </option>
        <option> text </option>
        .....
  </select>

 **autocomplete**
--------------------
-> previously typed data comes when cursor pointing to input box.
Semantic Tags
-------------
-> details,summary

Details
---------
Details tag used for detailed information.(Parent tag).

Summary
----------
Sumary tag is used for short information or Summarized.(Child tag)
-> Both are paired and block level tag

Syn
--------
<details>
<Summary> text </Summary>
place here data
</details>
-> Initially details doesn't visible only summary tag is visible .

  12.12.24
------------
**Output tag**
--------------
-> Output tag is used to displaying the javascript output within the same page.
-> it is a inline tag.


 **Base Tag**
---------------
-> Purpose of base tag is give support for url Shortcuts.
-> if Repeated address is available then base tag is useful (60% matching).

->  base Setting is present inside head tag only . keeps half the url & img keep half of the url during 
    Execution browser attached those url which are present in base & img.

-> one program contain only one base tag .
   -> The reason is Ambiguity issue if 2 base tag is used then browser getting confusion that which base tag browser use. if one is 
      is another one is wasted thats why we use only one base tag.

-> it is a unpaired tag.

 **I frame Tag**
------------------
->  i frame stands for Inline frame.
->  Embedding tags one tag inside another.
->  Inline tag(side by side).
->  page embedding ,video embedding , maps embedding.
->  file , video , googlemap.

  **form Tag**
-----------------
-> form is a container to hold multiple input elemements .
       action attribute
     --------------------
      -> specifes where to send the data.

    Method attribute
  --------------------
   -> get,post & dialouge.
   -> in which way having to send the data.
     1) get -> 
            - Reading the data
            - send the data but it is not secure.
            - limited upto sending 2048 char.
            - bind the data with url. ( http protocol hold the url ).
     2) post -> 
             - interactively communication with the server.
             - sending some keyword and from that key word it will fetch all the data.
             - binds the data request method / body / header (browser information or meta data) .
             - multipart form data.
 **Meta Tags** 
------------------
<meta charset="UTF-8">
-> data about data
   bg         web Page
   page settings & page configuration -> From browser Point of view not from user point of view.
   -> unpaired
   -> placed inside head Tag
   -> sending information to browser.

 **Charset**
-------------
->  Its a mediator/Interface which translates high level lang to binary code  & binary code into high level .
->  Uniform Text Format ("UTF-8") or Universal translation Coding System.
->  Browser use "UTF-8" in my Coding otherwise browser take its own Charset.

   **ViewPort**
---------------------
-> Content="width=device-width"/>
     - max width data = current Working device width.
     - browser width 800px = Content Width 1200px(then browser add side Scroll bar).

  

