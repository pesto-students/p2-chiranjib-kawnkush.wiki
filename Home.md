**Welcome to the p2-chiranjib-kawnkush wiki!**

**#Week-1 Assignment**

1.When a user enters an URL in the browser, how does the browser fetch the desiredresult ? 
Explain this with the below in mind and Demonstrate this by drawing a diagramfor the same.(2-3hours)

When a user enters the URL, below process is initiated by the browser.

![Screenshot_6](https://user-images.githubusercontent.com/91394678/168429759-2f887202-0013-44cb-873c-758f366f597f.png)

> > > > a.What is the main functionality of the browser?
> > > >   1. Browser collects the information from the webserver and display it to the requested user.
> > > >   2. Browser validates the response data and https code and renders the HTML, CSS and JS.
> > > >   3. Browser displays the contents to the user that can be a video, image or html elements etc.

> > > > b.High Level Components of a browser.
Let's see below How Broswer renders the response from the Web Server and what are it's components.
![image](https://user-images.githubusercontent.com/91394678/168430489-6e3b524b-ace6-4dbd-b2bb-ebcbb49b4a56.png)

User Interface 
UI shows the user a response data that has been sent to the browser by the web server of the requested website in a visual user understandable format. 
UI of the browser doesn't only show the webpage, it also shows the URL of the website, back/forward buttons, bookmark menu, etc.

Browser Engine
It acts as a bridge between the user and the Rendering engine, and also takes up the input request from the user and sent it to the rendering engine to process it.

Rendering Engine

It process and interprets the HTML, XML, CSS, and JS code along with the attached images, videos, gifs, etc files and put them into the UI screen by sending it through the Browser engine.
![image](https://user-images.githubusercontent.com/91394678/168480675-6c252eff-d6eb-4c7b-a89f-fefc7042c872.png)


Networking
This handles all the HTTPS, HTTP, and FTP calls and also looks for security issues.

JavaScript Interpreter
It is responsible for parsing and executing the JavaScript code and sends the outcome to the rendering engine.

UI 
This component uses the user interface methods of the underlying operating system. It is mainly used for drawing basic widgets.

Data Persistence
A Web Browser needs to store the data in real time like to store cookies, local storage, WebSQL, IndexedDB, FileSystem, etc. so it uses this data persistence module to process all the data storage-related things.


> > > > c.Rendering engine and its use.d.Parsers (HTML, CSS, etc)

> > > > e.Script Processors

> > > > f.Tree construction

> > > > g.Order of script processing

> > > > h.Layout and PaintingGuidelines:







1.Submit this assignment on GIT - Answer should be in readme File (with images) on GIT.2.Candidates should be able to explain how a browser works.3.What are the high level components of a browser?4.How each component works with each other. (For example: Networking component isthe one which makes HTTP calls, Data storage component is a browser’s persistencelayer which saves data locally such as Cookies and Local Storage.5.How Parsing works and its importance.6.The order of execution of scripts.Outcome:1.Under the hood understanding of how a browser works.2.What are the features a browser provides?3.What a browser is capable of doing.4.How a web page is translated from a string in a URL to a webpage.