
Object-Oriented Programming 和 Functional Programming的毛病在哪。 (yinwang0.wordpress.com)

LINK: https://news.ycombinator.com/item?id=6716399

monjaro 1341 days ago [+4]

这篇文章质量比较低，发表者就他的资格来说的话，应该理解的更深一些。

关于FP的批判从鸡毛蒜皮的true(你无法做到纯函数式，然后有副作用)到incorrect（在Haksell里创造一个环装数据当然不难-因为他提供了惰性）

对OOP的批判接近于不合理。当然funtions可以当对象。一个大致的对于object的定义（following Cook somewhat） is something that satisfies an interface along with some form of dynamic dispatch. There is no reason why a function can't fall under that definition. The distinction between “fundamental” and “derived” isn't a technical argument, it's pseudo-philosophical junk. As several others have pointed out, the fact that Java doesn't have proper first-class functions is also utterly irrelevant. In fact, it is possible to program in a very pure OOP manner in any language with proper closures.

如果作者是代表研究编程语言的人，那毫无以为这领域比较停滞。

> fzltrp 1341 days ago [-]
> 
> "这篇文章质量比较低，发表者就他的资格来说的话，应该理解的更深一些。"
> 
> 这得看这篇文章的受众人群是谁（你觉得S. Peyton Jones会跟他母亲说monad么？）。如果这篇文章是来回应大学生们的一次TA session中的讨论，是完全可以接受的，而且他甚至提供了高级文献的链接给好奇的人们。
> “A general definition of an object (following Cook somewhat) is something that satisfies an interface along with some form of dynamic dispatch. There is no reason why a function can't fall under that definition.”
> 
> 是的，但是为什么要有那种定义，如果你已经有function作为内置类型？相反，如果有内置function类型的需求，为什么要强迫程序员用那种不好的替代？那基本是这篇文章的观点：别把你自己关在一个范型的角落，而别的可能更适合某些工作。
> 
> “As several others have pointed out, the fact that Java doesn't have proper first-class functions is also utterly irrelevant. In fact, it is possible to program in a very pure OOP manner in any language with proper closures.”
> 
> 小心，你的措辞有点不合（至少我看来），你混合了两种观点，让他看上去就好像第二个证明了第一个，而并非如此。
> 
> “If the author is representative of the quality of researchers working on programming languages, it's no wonder the field seems stagnant”
> 
> 这说明你可能没有太关注这个领域。不管怎么说，这篇文章不符合你的标准（看第一点），所以这个男人的所有工作都不，所以整个领域都不？这两点有点太过了，你要考虑到作者并没有太注意小心自己的论点。
> 
> > monjaro 1341 days ago [-]
> > 
> > "这得看这篇文章的受众人群是谁"
> > 
> > 我不同意。像这样的低质量的文章，是很多大学生充满固执的关于他们不太理解的事物的观点的原因。他们认为你可以dismiss a huge paradigm，通过一句油腔滑调的“functions are not objects.”
> > 
> > “是的，但是为什么要有那种定义，如果你已经有function作为内置类型？”
> > 
> > 因为我们不能在没有定义什么是objects的情况下来讨论他们。我不理解你想表达什么。我只想澄清我的观点。
> > 
> > “小心，你的措辞有点不合（至少我看来），你混合了两种观点，让他看上去就好像第二个证明了第一个，而并非如此。”
> > 
> > 仔细想想你就知道为什么这两个实际上相关。他关于Java的陈述，事项表明适当的高阶函数和OOP在某种程度上是对立的（至少我认为这是他的观点，我还不太明白因为那明显是错的）。我是说单单合适的高阶函数对于OOP的纯形式就足够了，所以没有对立的。
> > 
> > “这说明你可能没有太关注这个领域。不管怎么说，这篇文章不符合你的标准（看第一点），所以这个男人的所有工作都不，所以整个领域都不？这两点有点太过了，你要考虑到作者并没有太注意小心自己的论点。”
> > 
> > 我就无视对我的说法，详细描述下我想说的。作者写了一篇充满初级错误的有关程序语言的文章，不仅在逻辑上还是技术细节上。如果他不能正确地做一个简单的论据，我将如何肯定他的研究不是充满这样的错误？在技术文章写作中很容易假装思想草率（disguise sloppy thinking）。
> > 
> > > fzltrp 1341 days ago [-]
> > > 
> > > "我不同意。像这样的低质量的文章，是很多大学生充满固执的关于他们不太理解的事物的观点的原因。" 
> > > 这并不只在大学生中发生（but that doesn't make the whole profession guilty of it all the time）。
> > > They think you can dismiss a huge paradigm with a glib one-liner: "functions are not objects".
> > > I don't think the article dismisses any paradigm whatsoever. It dismisses the entrenchment in one paradigm at the expense of any other. That's the main point. The explanation given is perhaps a little bit careless, I can concede it.
> > > Think about it a little bit and you'll see why they are actually very related.
> > > Relation does not imply causation, which I perceived in your wording, but I might have been mistaken. Was I?
> > > 
> > > His statement about Java is meant to imply that proper higher order functions and OOP are in opposition in some way
I don't think he meant that, but rather that the way Java never included functions as "primitive types" was a mistake because of that need of OO purity. The Runnable interface (or any interface containing a single method) is an example of that problem (there are other reasons which may support the existence of that interface though).
> I am saying that proper higher order functions alone are enough for a very pure form of OOP, so there is clearly no opposition.
That's debatable. I totally agree with you on the idea that FP let you implement OO. Likewise, OO let you implement closures easily (there's a duality there obviously, as in algebra vs coalgebra). However, I think that OOP (or FP) as a full fledged paradigm included in any language - and not just a library built on top of closures (or closures on top of objects) - makes a lot of sense: it let the language incorporate syntactic sugar for all the specific constructs related to OO, and it also enable the compiler to perform better code analysis (though I suspect that it should be possible with a library based implementation, but that would imply either the compiler to know about it, or it having a very flexible - plugin like - mechanism to include enhancements as libraries as well). I don't think that the latest evolution in Java to include FP is a coincidence. Many languages have already been mixing these paradigms with good success.
> I'm going to ignore the digs at me [...]
Good. Let's get that out of the way. I'm glad we're having a saner discussion.
If he can't make a simple argument correctly, how am I supposed to have faith that his research isn't similarly full of errors?
I understand your point better now. Initially, I was very afraid you'd be having the very same issue.


	
Ingon 1341 days ago [+4]


这篇文章看上去基本上是一次对函数式编程的攻击。如果你很关注Haskell，我认为创造它的家伙们很理解这个世界实际上充满了副作用。But the thing is that if they push the "pure" ideology to its limits they will uncover a number of useful things along the way. And that is the whole reason to stick to it. Maybe you don't find the usefulness of monads, but that doesn't mean that there is no value of composing part of you programs in this way. Otherwise you are stuck to the same old ways of doing things.


所以跟pure做朋友多我们有好处，但是这不意味着我们就应该坚持某事物紧紧因为如此。不幸的是在编程领域里大多数这样的问题的答案都是：”看情况“。

> 	mercurial 1341 days ago [-]
> 
>  "这篇文章看上去基本上是一次对函数式编程的攻击。"
> 
> 我不太懂。人们喜欢称很多语言（F#，Clojure）为函数式的，尽管他们并没有关于pure和impure的分界。所以这更应该算是对Haskell的一次攻击。
> 
> 并不是毫无根据，我想说。尽管monads很直白，但是monad转换器的堆栈实话说很痛苦，而且错误处理很悲剧。他并没有把整个概念变得无用，但是我认为前路是将效果系统（effect system）从类型系统（type system）分离出来。尽管waving it with "just use static analysis" is not, I think, a panacea（妙药）。对程序员来说是很有用的文档，而且可以帮助你组织你的代码（事实上，甚至在OO语言里这么做也很好）。而且并没有考虑到他将给你的超级强大的东西。没有异常处理的提前退出，强大而简单对于pure code的并发，等等。
> 
>> vimes656 1341 days ago [-]
>> 
>> "But the thing is that if they push the "pure" ideology to its limits they will uncover a number of useful things along the way."
>> 
>> 举例子说，新的优雅的parallelism/concurrency的一些实现方式，在不纯的语言里会变得很困难。
>> 
>> danieldk 1341 days ago [-]
>> 
>> 的确。比如，例如
>> http://hackage.haskell.org/package/parallel-3.1.0.1/docs/Control-Parallel-Strategies.html
>> 
>> 如果用一个不referentially transparent 以及lazy的语言，将会变得很困难。

jballanc 1341 days ago [-]

从一个数学的/理论的角度来看这篇文章，他是很有趣的，但是我认为他失去了更大的编程范式的观点（misses the larger point of programming language paradigms）。是的，PL研究者创造这些语言是有原因的，比如 object oriented, functional, procedural, imperative, declarative, logical等等，但是这些原因算是比较少的，如果有的话，可能就会是程序员选择这些语言的理由。

Ultimately, the main purpose of a programming language is to convey intent to other programmers. If calling an object a function just because it has a `__call__` method makes it easier to convey intent, then it doesn't really matter that the object is not really a function. Personally, I'd be interested in any research into the ability to convey intent using these different paradigms.


> rybosome 1341 days ago [-]
> 
> 关于自然语言，我同意一句类似你上述的话，“The main purpose of a ... language is to convey intent to other(s)”。（不好意思我砍了一些，我保证我会给你个结论=)）
> 
> I'm not sure I'd agree with respect to programming languages, however. These are artificial languages designed to convey a limited set of ideas, with varying degrees of abstractions over various concepts in electrical engineering and mathematics. Given this, the purpose of a programming language isn't just to communicate with others, it's also to shape how you approach problems.
> Anecdotally, learning the strict functional programming paradigm is what allowed me to pass an extremely difficult technical interview recently. The emphasis on dataflow and "do what I mean, not what I say" truly changed how I thought and approached problems. Previously, my years of experience in imperative languages lead me down a road that was a bit too missing-the-forest-for-the-trees when it came time to solve a difficult, interview-style algorithmic question.


dschiptsov 1341 days ago [-]

这个在很久之前就解决了，不用采取任何极端方式。简而言之，一门语言应该是大部分函数式的，意味着当你需要覆盖一个值，你就直接这么做。在一些很好的研究的语言，例如在Schema里你有set!在CLs，你有setf。

所有的monadic的东西（记住，monad不过是一种ADT，也就是abstract data type）已经是一种极端了，因为人们必须将代码组织成一种特定的方式。然而，人们也能用Scheme写monads，他们没有什么特别特殊的。

I think that monad madness it is of the same nature as over-engineering madness that plagues OOP - wasting of time and effort on construction of vast, meaningless class hierarchies.

On the other hand, to find a balance is the most difficult task. Scala, it seems, is close enough, but the ugliness of static typing - parametrized types polymorphism is still here. On the other hand, it avoids mutation whenever possible, uses persistent data structures and first class functions, which results in a much more reasonable and predictable, and, as a consequence, reusable and manageable code (modularity with almost no side-effects).

Yet another point is that there are literally tens of implementations of OOP features for CLs and even Schemes, which might suggest to you that OOP is just a set of conventions and rules - how to reference and dispatch methods - nothing but pointers and procedures, which are the most fundamental abstractions in CS.

The big ideas from Lisps, like everything is a reference, values have type (tags) not variables (you don't need Nothing to be a subclass of everything,) together with first-class functions without side-effects is that good-enough set of features for a programming language.

The point is that so-called "best of the both words" was discovered long ago in classic Lisps and it could be loosely called a mostly-functional language.


> quchen 1342 days ago [-]
> 
> 因为缺少类型系统，你不能在Scheme里有monads。你只能有monads的实例，但是用monad这种概念的要点在于在它之上进行抽象，为了得到可以和任何实例很好地一起工作的函数。
> > tree_of_item 1341 days ago [-]
> > 
> > 适用于任何monad的在Scheme里的函数可以作为一个另外的参数，接受monad操作。Macro可以隐藏这些，就像
> > 
> > ```lisp
> >     (with-monad m
> >       (monad-operation data))
> >
> > ```
> > 可以参考https://github.com/clojure/algo.monads ，是Clojure里的对此的一个实现
> > 
> > dragonwriter 1341 days ago [-]
> > 
> > “因为缺少类型系统，你不能在Scheme里有monads。”
> > 
> > 在几乎任何语言，你都可以有monads。缺乏静态类型意味着你没法保证他们的类型安全，但是monads在那方面和别的东西并没有什么不一样。
> > 
> > > tree_of_item 1341 days ago [-]
> > > 
> > > "> How does not having static typing prevent you from abstracting over monads?"
> > > 
> > > 他们可能讨论的是。。。。。
> > > >
> > > > dragonwriter 1341 days ago [-]
> > > > 
> > > > 是的（妈蛋，甚至对于很多支持monads的静态语言都是对的；Haskell的特性在于他的比大多数好的类型腿短，并不是仅仅有静态类型）。。。

> > PuercoPop 1341 days ago [-]
> > 
> > http://www.pvk.ca/Blog/2013/09/19/all-you-need-is-call-slash-cc/
> > 再想想吧，Paul Khoung带你用call/cc来实现一些monads。
> > 
> > dschiptsov 1342 days ago [-]
> > 
> > http://karma-engineering.com/lab/wiki/Tutorial10
> > > fzltrp 1341 days ago [-]
> > > 
> > > 真诚地想知道：这个提供类型安全么？
> > > > quchen 1341 days ago [-]
> > > > 
> > > > 不，那将很快乐地执行“`(sequence_ ((display 'a) nothing))`”
> > > > 

eonil 1342 days ago [-]

作者应该提到Smalltalk（当他提到纯OOP时）。没提到这个说明作者并没有真正地研究过纯OOP。作者不过提了一些OO风格的语言。我实在不知道为什么作者有资格可以争论纯OOP（with Python）（更像过程式的），或者Scalar（更像函数式）。
而且在文中，作者多次提到“大多OO语言”，这和主题并不联系-极端，纯OO语言。
提到Haskell是十分值得同意的，但是这些缺点已经在Haskell网站上发表了，这种事为什么Haskell支持不纯的操作。
我不理解为什么一个PHD可以写出这么弱的文章。

tikhonj 1342 days ago [-]

这是糟糕的。。。

Tehnix 1342 days ago [-]

你有没有注意到在C语言下实现一个环装数据结构或者随机数据生成器有多简单？对于Haskell可不一样。

我可能错了，但是，这难道不是一个环状数据结构（或者他们所指的）http://www.haskell.org/haskellwiki/Tying_the_Knot？

在一个像Haskell的语言，列表被定义成`Nil|Cons a(List a)`，创造类似环装或者双重链接的链表似乎是不可能的。然而，这不是这种情况：惰性考虑到了这种定义，这样做的步骤被称作系绳结。

> quchen 1342 days ago [-]
> 
> 是的。
> 
> `  oneTwo = 1 : 2 : oneTwo`
> 
> is a circular singly-linked list containing 1 and 2. If you wanted to change the 1 to a 4 though, you would not be able to do so without creating an entire new list. You can use Vector or Array (i.e. fixed-size containers) to make yourself a circular buffer, but the implementation will be very similar to what you would do in C.
> 
> > cbsmith 1341 days ago [-]
> > 
> > 哇塞。这个看上去好难。我赌你一定熬夜很晚做出这个。;-)
> > 严肃说：有时候因为你不太懂这个语言，所以事情变难了。请考虑这个可能性。
> > >  cbsmith 1341 days ago [-]
> > > 
> > > 要声明的一点： Just to be clear: the advice of "consider that possibility" is intended for the author of the article. quchen clearly knows the "easy" way to do this kind of thing with Haskell.

LukeHoersten 1341 days ago [-]

作者生成OOP的极端是“万物皆对象”，以及FP的极端是“FP是纯洁的”。

这个类比的问题是万物皆对象并不会对你多好，但是在Haskell，他的类型系统帮助你跟踪那些事纯洁的那些不纯洁。所以又一个帮你跟踪纯洁度的类型系统对你很有好处：lots of pure and extremely easy to reason about code. Non-deterministic (unpure) code is the same difficulty to reason about in any language. Isolating it from pure code just reduces the amount of code which is difficult to reason about.

	
j2kun 1341 days ago [-]

看上去作者以重新发明想法为自豪。我读过他的很多别的文章，他重新发明了Y组合子， the proof of the halting problem, and other such things. It appears that, perhaps partially by a perpetual mishap with diction and connotation, the author claims that his reinventions are original ideas, his opinions are fact, or that his insights are somehow deeper or his arguments are better.
I see this happen all the time, with myself and with others, and I think it's a common thing in mathematics (the author is in CS, so he might not get exposed to this as much as I do). I've seen undergrads finally realize that calculus makes sense and explain how much deeper their understanding is now that they've really thought about it, and I smile and nod my head. I've myself touted my own deep understanding like it's not completely trivial to somebody with years of experience.
I think this article shares that sentiment. The author has thought of on his own accord what we all consider a dead and beaten horse, and is shouting his thoughts from his proverbial mountaintop: no paradigm is perfect for every situation.
Best of luck to him for all his thoughts, but he'd better learn when and where to curb his enthusiasm if he wants others to take him seriously. For the record, this doesn't apply to his personal blog. I expect sooner or later he'll have a post talking about how Haskell's pure style is all about giving the sculpter more clay.

011011100 1342 days ago [-]

So does the author deny the existence of any sort of domain where these paradigms would be "right"? Or are they universally "wrong"? Also, he states a view or philosophy: "everything is an object" and then he says "this is wrong because I disagree. functions are not objects". Wow. If you remove the commentary about scala and python, which is irrelevant to his philosophical thesis, then what is his argument? And why is it not a matter of just having a different definition?


	
weland 1350 days ago [+27] ~(TODO子条目未完成)


This article is remarkably low on arguments, despite being so long. Just a few of its gems:
OOP is wrong because of its definition of an “object”, and its attempt of trying to fit everything into it. When that goes to the extreme, you arrive at the notion “everything is an object“. But this notion is wrong, because: > There exists things that are not objects. Functions are not objects.

This has two problems:

1. It's factually wrong. Smalltalk functions are first-class objects.
2. It fails to explain why that would be wrong (assuming it were, you know, true).
The author does give the (poor) examples of Python and Scala, which -- in his opinion -- incorrectly call a function an object, because only the __call__ and apply are the "function objects" one is trying to define, but they were "kidnapped" and jailed into their wrapping objects. IMO, this is ontologically incorrect. The same can be said of any object's definition: if I have an object called PlaneVector, the "vector object" itself would actually be only its x and y properties, which I have kidnapped and jailed into my object.
The fact that this structure (the object I'm defining in my programming language) is not the same as its counterpart in the world of ideas (i.e. the plane vector in maths) should be fairly obvious, despite using the same generic term (i.e. object) to denote both.
Behold, then, the straw man:
Most OO languages also lack correct implementations of first-class functions. An extreme is Java, which doesn’t allow functions to be passed as data at all. You can always wrap functions into objects and call them “methods”, but as I said, that’s kidnapping. The lack of first-class functions is the major reason why there are so many “design patterns” in Java. Once you have first-class functions, you will need almost none of the design patterns.
There are a lot of things wrong with Java, of course, which does not mean that they are also issue of object-oriented programming. Inheritance (sorry...) doesn't work both ways: the fact that a Lexus is prohibitively expensive doesn't mean moving vehicles are prohibitively expensive.
I have less of a problem with the author's treatment of functional programming. What he's essentially trying to argue is that:

Simulating them [side effects] with pure functions is doomed to be inefficient, complicated and even ugly. Have you noticed how easy it is to implement circular data structures or random number generators in C? The same is not true for Haskell.

IMO, this is true, but the isolation of side effects doesn't have to happen only by the ugly means he outlines next (i.e. monads) in every application. A typical CRUD application the web kids like to write can be written so that the only side effects involved are in fact modifications of the database, in which case the side effects are confined to SQL.

I also think there's an ontological error in this argument. Its foundation is that FP tries to "ignore" side effects even though they are real, but the examples the author gives are several layers of abstraction below. C also woefully ignores some of the side effects in the silicon (e.g. if you go low enough, calling a function with no side effects that does not even alter the state of the program will, in fact, alter the state of the underlying silicon, and quite substantially so), and I think it's reasonable to assume that we can't quite move the debate into which of those should be ignored or not.

All languages abstract the silicon away, and it's not only good that they do, it's what they were built for. I honestly don't miss hardwiring relays.

> w0utert 1342 days ago [-]
> 
> There are a lot of things wrong with Java, of course, which does not mean that they are also issue of object-oriented programming. Inheritance (sorry...) doesn't work both ways: the fact that a Lexus is prohibitively expensive doesn't mean moving vehicles are prohibitively expensive.
> But isn't the main point of the article that OOP just doesn't always fit the problem domain, that sometimes you want to model something in a way where forcing it into objects (nouns and verbs) only adds complexity without benefits?
> 我不认为这篇文章在任何方面上黑了OOP，除了当那变成了一种教条，就是任何东西都必须是一个对象，在Java里就是这样 I've written many different types of programs in various languages, and I can only agree that sometimes, OOP simply isn't what you are looking for. Think about streaming data processing for example, or something reactive like a network service. Surely some parts of the outside interface or the 'glue' between the outside interface and the actual number crunching or request processing can be modeled using OOP, but at the core, there's all kinds of processing on blocks of data or asynchronous IO going on that doesn't need objects and methods, and doesn't add to code clarity or stability in anyway (on the contrary even).
> 
> The article basically perfectly describes why I very much prefer programming in Python or C++/Objective-C over Java: they allow me to mix and match different programming paradigms for different problems.
> 
> > chriswarbo 1342 days ago [-]
> > 
> > "我不认为这篇文章在任何方面上黑了OOP，除了当那变成了一种教条，就是任何东西都必须是一个对象，在Java里就是这样"
> > 
> > 但是java没有把所有东西变成对象。最明显的是原始类型不是对象（int, bool, float, etc）而且java有硬连接的控制结构（for, while, if, try, etc.），这不是OO（跟Smalltalk相比，例如；"ifTrue"是逻辑对象的一个方法，each是集合对象的方法times是数字对象的方法）。他的类和方法也不是对象，就像他们在Smalltalk，Python等等。
> > 
> > 我要表达，Python的first-class的类和first-class的函数/方法使它更加的“虔诚的OO”胜于Java。
> > 
> > 仅仅因为所有代码都要在一个类里，不意味着所有东西在Java里都是一个对象。我不知道为啥人们总这样说。
> > 
> > > bad_user 1342 days ago [-]
> > > 
> > > 我在java里最喜欢的是String实例，他们是对象，但是把他们相加（用+）并不是一个方法调用，因为Strings同时也是原始的，算是，所以+事实上要么消除了（如果加两个常量）要么代码被翻译成了由专门的StringBuilder实例负责的连接（concatenation）。JVM甚至不过假装一个静态方法被调用了。他只不过很简单的吐出了写字节码。
> > > 
> > > 举例说，在java里没有可以用来加东西的接口，因为从语言的角度来看，加整数和加字符串完全不一样，也和加BigInteger不一样，也和加BigDecimals不一样。好吧，卖弄下学问，字符串相加事实上就是连接，因为字符串事实上就是Chars的列表。我知道，把他们混为一谈不合理。
> > > 
> > > 但是请等等，BigDecimal和BigInteger实际上实现了Number类的。但是现在在Java的领域里Numbers连monoids都不是，更不必说rings（因为哦，你还有惩罚）。让我们甚至不要提所有实数都有自然顺序。认真说，人们怎么能这么挫？
> > > 
> > > 你需要明确的的类型，又不想失去类型类或者别的类似物，就意味着你不能写操作Number的函数，因为没有这种东西而且你不能自己实现他。
> > > 哪些抱怨Java太OOP的人失去了他们通往达人道路（way to enlightenment）上的很多教训。
> > > 
> > > cbsmith 1341 days ago [-]
> > > 
> > > 仅仅一次，我希望看到有人缅怀“并不是所有东西都该成为一个对象”被用作为一个万物皆对象的语言的例子。
> > 
> > weland 1342 days ago [-]
> > 
> > But isn't the main point of the article that OOP just doesn't always fit the problem domain, that sometimes you want to model something in a way where forcing it into objects (nouns and verbs) only adds complexity without benefits?
> > 
> > Perhaps that's the point of the article, but the fact that a programmer might want to use a paradigm in an unfit manner is arguably not a problem of the paradigm.
> > 
> > OOP is fairly foreign to my daily work, so I'm not too attached to it, but I think a lot of the criticism it receives is unfair. It gets a lot of crap because Java and C++ implement it incompletely (and the part that they do implement is done quite poorly), and people naturally think it's a problem of the paradigm itself. I think 90% of the "OOP is bad because..." arguments are routinely handled with "Yeah, Smalltalk actually solves that by..." and should actually be phrased as "Java is bad because...".
> > > tsahyt 1342 days ago [-]
> > > 
> > > not a problem of the paradigm
> > > 
> > > 没错，我看OOP最主要的问题是提倡他的人们宣城这是写可维护代码的唯一的方法，这当然是错的。事实上OOP并不能很好地解决一些问题（translate to）。也有些情况FP不能像别的范型一样起作用。简而言之没有银弹，任何范型的推广者都应该明知这点。
> > > > weland 1341 days ago [-]
> > > > 
> > > > "没错，我看OOP最主要的问题是提倡他的人们宣城这是写可维护代码的唯一的方法，这当然是错的。"
> > > > 是的，我的观点类似。There are problems that naturally lend themselves to being modeled using objects, and others which have to be beaten into submission. Not having to beat them into submission with half-witted OOP implementations, like C++, does help, but it is not always sufficient to take away the sensation of "unnaturalness", if you don't mind the invented word.

> > keypusher 1341 days ago [-]
> > 
> > 在java中一切都不是对象，作者没有这么宣城。他指的语言，万物皆对象的是Python和Scala。
> > 
> > bad_user 1341 days ago [-]
> > 
> > Searching for the main point, when the arguments brought forth to support the conclusion are wrong, does not make sense.
> > 
> > From elementary mathematics, A => B only makes sense when A is true, because falsity implies anything. And I know that productivity and all the other traits that matter haven't been proven formally for the paradigms we talk about, but in our flame-wars we could at least pretend to be scientists.
> 
> austinz 1342 days ago [-]
> 
> mercurial 1342 days ago [+8]
> 
> olau 1342 days ago [+3]
> 
> Keyframe 1342 days ago [+1]
> 
> pjmlp 1342 days ago [+2]
> 
> rdsubhas 1341 days ago [+2]
> 

stevecooperorg 1342 days ago [-]

让我想起这篇论文；
"The Interactive Nature of Computing: Refuting the Strong Church-Turing Thesis" -- http://cs.brown.edu/people/pw/strong-cct.pdf

"The theoretical nature of computing is currently based on what we call the mathematical worldview. We discuss this worldview next, contrasting it with the interactive worldview."



joe_the_user 1342 days ago [+3]

本文很有趣。

这是第一篇我读过的有关FP的批判文（作者是懂得他们的家伙的（shit....））

我准备等我有机会看看miniKanren。

我做过很多数学，不过貌似比作者少，但是我有个类似的感觉-难懂的事物可能并不是最好的工具，尽管他们很美丽。而漂亮的抽象为了他们本身肯能会是一种危险的反模式 as much as excess hacks and simplicity。（恕无能。。。原文为And beautiful abstraction for its sake can be a dangerous anti-pattern as much as excess hacks and simplicity.
）

debacle 1341 days ago [+1]

我认为本文的亮点就是你不用理解OOP和FP就能得到PhD。


username42 1342 days ago [+1]

OOP和纯FP都没错。他们在类似Scala的语言里配合的很好。作者指出了“在Scala，函数不过是有一个叫apply的方法的对象”，并抱怨了在java里缺少“一等函数”。事实上，这些语言支持用高阶的概念来得到函数的干净的模型化（In fact, these languages supports clean modelisation of the algorithms using high level concepts. ）。The target is a microprocessor that understand low-level imperative code with side-effects. If you look only at the first steps of the transformation, it may always look wrong. The distance between the code and the execution may make the program more difficult to analyse but it is a normal price for abstraction. The only thing that is wrong is that the author is looking at high level languages with a focus on low level semantic. The fact that "int" is not really an object in many languages is becoming more and more an implementation detail.


aklein 1341 days ago [+3]

这个人还在继续计算机科学的PHD么？

“如果你往深里看，monads使程序变得复杂，难以写，monad变形器不过是肮脏的hacks”。
哇，我只想说哇。

codygman 1341 days ago [+1]

我认为OP（译者：话说这个词是啥)错误地解释了“极限函数式编程”为“我们从来没有副作用，制造函数”。

另外啥是“极端函数式编程”？仅仅是用FP的范式，对数据类型抽象而不是OOP范式和对象？“极端函数式编程”没有利用do notation，ST monad，以及其他，仅仅用纯函数来编程因而一事无成？

我认为作者应该先定义什么是极端OOP和FP，在黑FP之前（主要对于FP和haskell，因为其他的不隔离副作用）。


DanWaterworth 1342 days ago [+1]

函数式编程无法变得有效（如果副作用不存在）。所以争辩FP没有用（存在有东西不纯。副作用是存在的） 是废话。

sorincos 1342 days ago [+7]

“缺少第一阶级的函数，就是为什么java有这么多设计模式的原因。当你有了一等函数，你就基本不需要这些设计模式了。”

哈这是一个很直的论点，我好想听听你怎么用一等函数去除设计模式。是不是意味着这样去除：分享知识不再重要，如果我们都很开心编程就变成艺术了？
> icebraining 1350 days ago [-]

> 看 http://c2.com/cgi/wiki?AreDesignPatternsMissingLanguageFeatu... 还有这重点看下 http://www.norvig.com/design-patterns/
> 
> dragonwriter 1350 days ago [-]
> 
> 




lukaseder 1341 days ago [+3]

叹气。。。又是一篇充满好处坏处的关于FP vs OO的讨论。

伙计们，听听Simon Peyton Jones他自己说的：“haskell没有用”。他和 Meijer在这个视频里讨论了。http://www.youtube.com/watch?v=iSmkqocn0oQ



zamalek 1342 days ago [+1]

如果我们接受作者的论点；那么语言正确的类型是啥？混合？一种FP-OOP-CES-actor-message-passing语言？

认真说，我认为就我们现在有的，我们还有很大的提升空间。我记得一句话说“编译器是给电脑制作的，而不是人脑”，我开始越发的同意这个了。我们的思想是原始的以及OOP的，函数式和线程要的太多了（证据：所有的软件都有bug）。所以当作者呼唤OOP和FP的时候，我认为编程语言却是真正缺失的。

aufreak3 1341 days ago [+2]




turingbook 1328 days ago [+1]

作者似乎已经删了原文，发了一篇回复haskell届尖锐的评论。https://yinwang0.wordpress.com/2013/11/09/oop-fp/

原文的一些内容被发在了https://yinwang0.wordpress.com/2013/11/16/pure-fp-and-monads/

nickthemagicman 1341 days ago [+4]

有木有二者混合物？我很喜欢循环。。。


wes-exp 1341 days ago [+1]

尽管说不好，我同意作者说，OOP做错了（例如Java）是很恐怖的。他将导致FactoryFactoryFactory以及一堆疯狂无理的东东。

anuraj 1342 days ago [+2]

用适合工作的工具。编程语言和范型只是工具。工具比不上结果的产品-某一时期。


jokoon 1342 days ago [+1]

我不知道你，但是我感觉这场辩论有点压抑。语言总是有一种自己的品味和角度，来处理他的输出或者执行机器码。一门语言总会对事物抽象，这样她就能更好的被人的大脑处理。

给一门语言用某种方式确定方向总会有问题，因为在你设计东西时没有所谓的完美，只有妥协。一门语言的方向是很多选择中的一种，这只会在某种情况下比别的更好。

拥有可以干事的语言要保持感激，如果不，你就做一个适合你的，或者尽量同时拥有OOP和FP的特性。我无法理解人们为什么可以批判编程风格和语言，而不努力去理解为什么这种或这种编程语言已经很棒了。

顺便，你无法直接评判出一个语言是好是坏，就想你评测英语或者汉语或者西班牙语和法语。

我只想知道FP和OOP如何解决特定类似问题，何时用这种比那种好。因为我们坦诚点，编程风格和理论没啥关系，你只能在你必须制造某种东西时来评价他。


drharris 1341 days ago [+1]

我认为这将变成那种one-word啥都没说的网站之一。OOP和FP都没错误，只有在人们应用错误的时候出现一些错误。

cLeEOGPw 1341 days ago [+1]

我认为不管这篇文章的所有错误，都认为极端OOP和极端FP都是基本上相同的糟糕，平衡二者将得到最好的结果。


eli_gottlieb 1342 days ago [+1]

This ignores the rise of effect systems, which take monadic effect-handling and place it into the realm of static analysis, where it belongs.

Disciple is the future.


OhHeyItsE 1341 days ago [-]

上http://www.scala-lang.org/，然后大家都开心了。

hawleyal 1341 days ago [+1]

一派胡言。



