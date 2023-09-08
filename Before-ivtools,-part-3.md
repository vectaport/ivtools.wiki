Arriving back in Minnesota in the late summer of 1985, I wanted to join with others ex-Honeywell colleagues to start a business.  I had become curious about the concept of objects<sup>D1</sup> and that curiosity seemed to go well with my experience in flow-based video hardware.  What if objects could flow?  I helped some friends write a proposal to the National Science Foundation about making a development environment for real-time imaging algorithms.  My contribution was focused on the programming model to use to represent processes that would run across several pieces of interlinked video hardware.

While we waited for the NSF SBIR (Small Business Innovation Research) grant to be rewarded, these guys were working with a University of Minnesota Civil Engineering Professor to develop a video processing system that could detect and count cars on the freeway.  It required custom software and hardware that could place detector elements across a lane of the freeway (on the monitor), and accumulate statistics for these "dels" in real-time.  Then an adaptive algorithm was developed that could distinguish between car vs no car, while not being confused by shadows.  I worked on converting the prototype algorithm written in a scripting language over to the real-time hardware.  It was quite exciting to hook up all the software and hardware to actual cameras at the MnDOT traffic management center, and watch it tirelessly count cars all day long.  I invented a way to score the performance of the system by comparing the pattern of detector on/offs to the on/offs of the actual data which we manually recorded (the time the car entered the detector elements until the time it left).

Then finally we got the NSF grant, purchased a rack of video processing hardware, and I sat down to write the language users would use to interactively develop algorithms on the system.  Well not strictly algorithms, as these would be flow-based processes executed across a graph of processors. Obviously this was all quite inspired by our experience at Honeywell and work on the Image Research Lab where we used a scripted command language to string together imaging analysis systems.  And my focus on a graph-oriented approach was inspired by years of conversations with Karl Fant on his more natural theory of process representation.

I created a graph structure to be the internal or back-end representation of the command language.  But now I had to figure out how to write the front end of this programming language.  The rack of video processing hardware we had purchased came from a Massachusetts company called Datacube, and they delivered it with a Unix-like operating called OS-9.  OS-9 had a copy of yacc (yet another compiler compiler), a parser generating tool written by Steve Johnson at Bell Labs.  It seemed the right, or Unix, way to create a parser for the language I was working on.  Years later I found out that Steve had written the first version of yacc in B, the predecessor language to C, as his offering to his R&D colleagues at Bell Labs to improve their chances at writing good parsers for programming languages.  Then he went off on sabbatical for a year to Canada, and when he returned found out that Dennis Ritchie had not made use of yacc to write the C programming language, and someone had already rewritten his yacc in C.

Instead I went to the bookstore at the University of Minnesota and found a textbook by two University of Wisconsin professors, Fischer and LeBlanc, that explained how to write the front end of a language compiler (a compiler converts the textual program into an internal representation that can run on hardware).  They described a pipeline of processes that scanned the text, parsed it into meaningful data, then converted it into internal ready-to-execute data structures.  In February of 1989 I remember finally getting down to work on this system, borrowing syntax for expressions from C, extending those expressions to incorporate streaming operators that would automatically vectorize scalar operations.<sup>D2</sup>  But at the same time I remember being quite glum as I was trudging thru snowfall to get a bite to eat as I worked all weekend, because I was in the cold and snow as my wife was way off interviewing for her residency position in warm and sunny San Francisco.  Patience was always my problem.

But it all worked out.  We never quite realized the system for developing real-time imaging algorithms, partially because we ran out of money, and partially because our company disbanded over the next few years, me leaving first when my wife got into the residency program at the University of California San Francisco.<sup>D3</sup>. I was paid off my ownership in the company over a few years, but when the money ran out I accepted a final delivery of the source code to the front-end of a compiler I had written back in Minneapolis.  And by then I had a use for it, to add a command (or macro) language to an open-source drawing editor I had started to maintain and extend.  People (never) ask me why I didn't use the other embeddable scripting languages of the 1990's for this purpose, like Tcl or Python.  Then (if they ever did ask) I'd have to just point to my scripting language and say "but this is from the '80s."<sup>D4</sup>

It took a while to fully realize the streaming operators I conceived of back in 1989. The original concept was a stream would be applied to a scalar operator, overdriving it into a vector operation, producing a new stream that could overdrive other operators.  This has worked since the 1990's, but now with ivtools-2.0 these operators can be nested arbitrarily deep.  There are three pre-defined stream operators, show here in order of their precedence (like multiply has higher precedence than addition):

* `..` iterates from its first operand to its second operand, i.e. `0..10` --> `0,1,2,3,4,5,6,7,8,9,10`
* `**` repeats its first operand by its second operand, i.e.  `0**10` --> `0,0,0,0,0,0,0,0,0,0`
* `,,` concatenates two streams, i.e. `0..5,,5,,0` --> `0,1,2,3,5,5,4,3,2,1,0`

Some examples of overdriving a scalar operator with a stream:

* `0..10*2` --> `0,2,4,6,8,10,12,14,16,18,20`
* `0..10%2` --> `0,1,0,1,0,1,0,1,1`
* `1<<0..10` --> `1,2,4,8,16,32,64,128,256,512,1024`

And finally some examples of nesting streaming operators:

* `0..10**2` --> `0,0,1,1,2,2,3,3,4,4,5,5,6,6,7,7,8,8,9,9,10,10`
* `0..(10**2)` --> `0,1,2,3,4,5,6,7,8,9,10,0,1,2,3,4,5,6,7,8,9,10`





Prev: [[Before ivtools, part 2]]  Next: [[Prelude to ivtools]]

<sup>D1</sup> <sub>Later I wrote an SBIR (Small Business Innovation Research Grant) proposal to develop a graph-oriented language that would encapsulate data in objects that I called nouns to be acted on by methods that I called verbs.  Odin was the proposed language name, and the verb/noun concept was similar to what is now called duck-typing -- if it walks like a duck, and quacks like a duck, it's a duck.  </sub>

<sup>D2</sup> <sub>Johnston, S.E., Fitch R.C.; Command Language for Developing Real-Time Signal and Image Processing Applications; Nov 1988; 1988 Cambridge Symposium on Advances in Intelligent Robotics Systems, 1988, Boston, MA; SPIE Proceedings on Automated Inspection and High Speed Vision Architectures II, vol. 1004; https://doi.org/10.1117/12.948997</sub>

<sup>D3</sup> <sub>In March 1989 on Residency match day, my wife and I avoided the other soon-to-be doctors who had prioritized San Francisco as their number one choice, because it was well known that UCSF only took a single graduate of the U of M Medical School into their program each year, and Laura had been accepted.  As it turns out all four applicants from the U of M got into the UCSF residency program that year.  The AIDS epidemic in San Francisco had shifted the dynamics of trainee supply and demand.</sub>

<sup>D4</sup> <sub>I named the interpreter that eventually got integrated into ivtools comterp, the best I could come up with, inspired by a product we had used called C-terp, a commercial debugger for the C programming language that allowed you to single step through a C program, making it possible to quickly isolate and remove bugs.</sub>