# Article 1: WhiteSpace: Tabs V.S. Spaces

For the past 22 years there have been a debate about white space in code languages. should programmers indent their code using spaces or tabs?

Code can be written in many different ways, but the way code is formatted also varies. For example, you can choose to indent lines with tabs or spaces. Both methods are good, but the discussion remains, which method is better?

At first glance, the discussion seems subjective and it is just what a programmer chooses. A 2016 study by Google shows that the “tabs vs space” discussion certainly also has objective sides.

For example, it is claimed that using tabs results in smaller file sizes than using spaces. Although spaces would again lead to higher accuracy. At the end of the day, a computer won't care how the whitespace is set up because it can be read either way.


As mentioned above, Google has devoted a study to which method would be better. As they said themselves: “We are going to parse a billion files among 14 programming languages to decide which one is on top.” To arrive at a result, Google checked the files of 400,000 Github repositories. Only the files written in the top languages were viewed.


The outcome of this research was that in most languages (except Go and C), the use of spaces as white space is by far the most popular way. Unfortunately, the outcome of the investigation did not lead to peace in the development world, the article from Google went viral in which both parties reiterated their arguments.

As a programmer on Hacker News wrote:

_“After 20+ years of listening to the tabs-vs-spaces debate and considering all the legitimate points that both sides have, many have made the following observation and it’s what resonates with me the most..._

_In an ideal perfect world, _all_ of programmers and _all_ text editor tools would use tabs specifically for indentation and spaces specifically for alignment. But, we don’t live in that perfectly coordinated world so spaces maintains the most fidelity — at the expense of programmers not being able to instantly customize the indentation from widths of 2,4,6,8.”_

During the minor there was constant emphasis on writing readable code. Spaces and tabs are therefore of great importance when writing code. I personally prefer to use tabs to indent and have set this in my Eslinter. When I write a function I also use spaces in parentheses and variables to keep it readable. An example:

```js
Const helloWorld={console.log(‘hello world’)}
```

I would never write the above code like this because I don't find it readable. To begin, I'll add spaces to get the following code:

```js
Const helloWorld = { console.log(‘hello world’) }
```

To make this piece of code even more readable I use tabs to indent and in the end you get the following:

```js
Const helloWorld = {
     console.log(‘hello world’)
}
```

In the end we can argue endlessly about which is better, but the bottom line is that everyone has their own preference.

I found a good example of this during one of the weekly nerds. I had never seen the way in which Krijn Hoetmer writes his CSS code. For example, he stated that it is strange that we only write CSS on the left-side of the screen and this is a waste of all the space on right-side the screen.
Krijn writes his CSS across the whole width of the screen, it is completely unreadable to me and many others. 
For Krijn it is pleasurable to write like this and readable.
Krijn did explain that when he works with projects he formats his code with spaces and tabs so that others can read his code too.

So in the end it doesn't matter how you indent in code, as long as you make sure that when you work together or code transfers hard agreements have been made about formatting the code so that it is readable for everyone involved!

## Sources:

https://thenewstack.io/spaces-vs-tabs-a-20-year-debate-and-now-this-what-the-hell-is-wrong-with-go/

https://javascript.info/coding-style#:~:text=Spaces%20are%20more%20common%20nowadays,)%20%7B%20%2F%2F%20...%20%7D

https://kennethreilly.medium.com/tabs-vs-spaces-3c24defa7c9e