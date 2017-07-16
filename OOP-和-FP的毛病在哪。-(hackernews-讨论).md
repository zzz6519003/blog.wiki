Object-Oriented Programming 和 Functional Programming的毛病在哪。 (yinwang0.wordpress.com)

monjaro 1341 days ago [+4]

这篇文章质量比较低，发表者就他的资格来说的话，应该理解的更深一些。
> fzltrp 1341 days ago [-]
> 
> "这篇文章质量比较低，发表者就他的资格来说的话，应该理解的更深一些。"
> 
> 这得看这篇文章的受众人群是谁（你觉得S. Peyton Jones会跟他母亲说monad么？）。如果这篇文章是来回应大学生们的一次TA session中的讨论，是完全可以接受的，而且他甚至提供了高级文献的链接给好奇的人们。
> > monjaro 1341 days ago [-]
> > 
> > "这得看这篇文章的受众人群是谁"
> > 
> > 我不同意。像这样的低质量的文章，是很多大学生充满固执的关于他们不太理解的事物的观点的原因。他们认为你可以dismiss a huge paradigm，通过一句油腔滑调的“functions are not objects.”
> > 
> > fzltrp 1341 days ago [-]
> > 
> > "我不同意。像这样的低质量的文章，是很多大学生充满固执的关于他们不太理解的事物的观点的原因。"
> > 
> > 


	
Ingon 1341 days ago [+4]


这篇文章看上去基本上是一次对函数式编程的攻击。如果你很关注Haskell，我认为创造它的家伙们很理解这个世界实际上充满了副作用。

> 	mercurial 1341 days ago [-]
> 
>  "这篇文章看上去基本上是一次对函数式编程的攻击。"
> 
> 我不太懂。人们喜欢称很多语言（F#，Clojure）为函数式的，尽管他们并没有关于pure和impure的分界。所以这更应该算是对Haskell的一次攻击。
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
> rybosome 1341 days ago [-]
> 
> 关于自然语言，我同意一句类似你上述的话，“The main purpose of a ... language is to convey intent to other(s)”。（不好意思我砍了一些，我保证我会给你个结论=)）

dschiptsov 1341 days ago [-]

这个在很久之前就解决了，不用采取任何极端方式。简而言之，一门语言应该是大部分函数式的，意味着当你需要覆盖一个值，你就直接这么做。在一些很好的研究的语言，例如在Schema里你有set!在CLs，你有setf。

所有的monadic的东西（记住，monad不过是一种ADT，也就是abstract data type）已经是一种极端了，因为人们必须将代码组织成一种特定的方式。然而，人们也能用Scheme写monads，他们没有什么特别特殊的。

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
