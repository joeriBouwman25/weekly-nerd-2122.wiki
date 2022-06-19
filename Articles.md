# Articles

## Article 1: WhiteSpace: Tabs V.S. Spaces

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

### Sources:

https://thenewstack.io/spaces-vs-tabs-a-20-year-debate-and-now-this-what-the-hell-is-wrong-with-go/

https://javascript.info/coding-style#:~:text=Spaces%20are%20more%20common%20nowadays,)%20%7B%20%2F%2F%20...%20%7D

https://kennethreilly.medium.com/tabs-vs-spaces-3c24defa7c9e

## Article 2: What if I'm not good enough?

In the past half year, I’ve learned a lot about writing clean code, code standards and readable functions. During the minor I’ve achieved the highest grades in my study career.  But still there is a voice in the back of my head that will say “is it good enough? Can I do this?” and so on.

This little thought that keeps on popping up can be diagnosed as “the imposter syndrome”
The imposter syndrome was mentioned for the first time in a 1978 article by psychologist Suzanne Imes and Pauline Rose Clance about high-achieving professional women. Experts did find out that the imposter syndrome is common among both women and men.
Psychoplogist Susan Albers explains the imposter syndrome: 
 
“It’s the feeling that everyone else knows exactly what they’re doing, but you feel lost”

So there’s been an awareness on the imposter syndrome for quite a while now and many people has claimed they have suffer from it at times. Though I believe that the imposter syndrome is more difficult to Web Developers because of the ever-changing techniques we’re facing.

Looking back at the past half year, to me personally the imposter syndrome keeps on creeping up every time we had to learn a new technique. Teachers would show me pieces of code that I couldn’t understand. Seeing my peers work straight away with the exact same code could made me feel very unsecure about my own knowledge.

This insecurity results in me working very hard to get to the same level as my classmates. I know by myself that it is not rational to think this way, but it happens. When I finally set up a nice project, I often can't look back on it with pride because I keep comparing it with others.

Sometimes it also happens the other way around, when I understand the matter immediately and the rest of the class don't. It feels like I'm not doing it right or that I'm cheating.

During the minor it was often mentioned that the imposter syndrome could be prevented and that you should not be discouraged by it. I researched for myself if there is a way to get rid of the failing feeling and came across an article by Susan Albers.

Key points for me were to believe and accept positive feedback, when the uncertainty hits look back at the positive feedback that will tell me:
 
"you can do it"

I also stopped comparing myself to others and especially following my own path. Everyone is different and learns in their own way and pace. Especially stopping comparing with others helps me a lot and I've been writing my code for a month now with a lot less worries and uncertainty!

The Imposter syndrome will continue to exist and it is therefore important that people are aware of this syndrome and how you can tackle it, in the end everyone walks their own path and in their own way, this outweighs how others perform.

### Sources:

https://www.verywellmind.com/imposter-syndrome-and-social-anxiety-disorder-4156469#:~:text=Impostor%20syndrome%20(IS)%20refers%20to,perfectionism%20and%20the%20social%20context.
 
https://health.clevelandclinic.org/a-psychologist-explains-how-to-deal-with-imposter-syndrome/
 
https://psycnet.apa.org/record/1979-26502-001
 
https://www.healthline.com/health/mental-health/imposter-syndrome

## TypeScript

During one of the Weekly mingles we had a workshop about TypeScript. We received this course at the digital agency Label A. Timothy and Gavin (both working at Label A and both followed the minor web development) gave this course. In the course they explained about the use of typescript and what its advantages are:

- You will immediately see errors in your editor, you can solve them before you put the code live.

- It's Static and flexibly typed

- You get fewer runtime errors

This in turn results in fewer bugs and faster coding.
Typescript is used by almost every digital agency to achieve consistency and bug prevention on a large scale.
 
I had never worked with typescript before and I therefore wondered: _"You can also work with a linter instead so why use TypeScript?"_

I was wrong, you often use a linter when saving your code or when there is already code. Typescript immediately “punishes” you when an error is made so that you can solve this immediately.  Linters also strongly depends on how you configure them whether it detects the correct errors.

So TypeScript is actually a strict version of JavaScript. The code style is object oriented. With Typescript you write in advance what objects and functions will look like, when you want to use this object or function it only accepts the values you described earlier. If this is not correct, you will immediately receive the error back.
 
How Does TypeScript work?
Typescript is installed as an NPM package after which you write your code in a ```“.ts”``` file instead of a ```“.js”``` file. Unfortunately, this ```.ts``` file (.typeScript) cannot be read by browsers and must be converted to javaScript before the code is sent to the browser.
 
As described above, you first indicate in type script how objects and functions are constructed. This seems like more work, but because you can reuse many objects and functions, this is in practice a lot less work. 
You describe objects and functions as follows:

```js 
  // Function that returns a string
  let a: () => string;
 
  // Function that takes a string parameter, and returns a string
  let b: (parameter: string) => string;
 
  // Function without parameters that returns nothing (void)
  let c: () => void;
 
  // Function that takes a person parameter (object with id: string and name: string), and returns nothing
  let d: (person:{id:string, name:string}) => void
```

When a variable deviates from the specified data type, Typescript will give an error. When you have defined an object you can, export it and paste it into other objects or functions as done below:

```js
export type Employee = {
  name: string,
  age: number,
  city: string,
  interests: string[],
};
 
export type Company = {
  name: string,
  address: string,
  postal_code: string,
  city: string,
  employee_amount: number,
  employees: Employee[],
};
```

So you see that object employee is put in the Company object, so you can nest and reuse Typescript objects. The big advantage of this is that the chance of errors is considerably reduced.

The course at Label A convinced me of Typescript, even though I was critical of it at first, so I have delved more deeply into Typescript since the course and now use it myself to make fewer mistakes.

### Sources

https://www.mariokandut.com/what-is-linting-and-how-can-it-help-you/

https://www.typescriptlang.org/

https://www.npmjs.com/package/typescript

https://www.w3schools.com/typescript/typescript_intro.php

 




