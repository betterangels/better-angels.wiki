There is no currently existing git documentation that's any good.  If you want to learn git, you should read through a lot of different things about git to get a sense.  Don't worry if there's stuff you don't understand, that is inevitable because there's no good git documentation.  You will start to get a sense as you read more.  It will also help to go back to things you have already read later after having read other things, because the other things might help with difficulties in the things you already read.  This is how [hermeneutic cycles](https://en.wikipedia.org/wiki/Hermeneutic_circle) work.

# Conceptual Introductions to Git

* [Git for Computer Scientists](http://eagain.net/articles/git-for-computer-scientists/)
* [Git Fundamentals in 30 Minutes or Less](https://maymay.net/blog/wp-content/uploads/2008/11/git-fundamentals-in-30-minutes-or-less.pdf)

# Git Guides

Short:
* [Git is Simpler than you think](http://nfarina.com/post/9868516270/git-is-simpler)
* [Good git tutorial](https://www.sbf5.com/~cduan/technical/git/)
* [Git from the Bottom Up](https://jwiegley.github.io/git-from-the-bottom-up/) -- git through git internals
* [Git for ages 4 and up](https://www.youtube.com/watch?v=3m7BgIvC-uQ) -- I haven't watched this yet so Idk if it's good, _Think Like a Git_ links to it

Long:

* [Think Like a Git](http://think-like-a-git.net/)
* [Git Magic](http://www-cs-students.stanford.edu/~blynn/gitmagic/)
* [A Hacker's Guide to Git](https://wildlyinaccurate.com/a-hackers-guide-to-git/)
* [Pro Git](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain) -- Chapter 10 (Git Internals) explains what is really going on in git
* [Git Internals](https://github.com/pluralsight/git-internals-pdf/raw/master/drafts/peepcode-git.pdf) -- Earlier Git internals book by Scott Chacon, who coauthored _Pro Git_

# Stackoverflow Questions

* [Links to things about how git works, not just how to use it](http://stackoverflow.com/questions/261557/what-do-i-need-to-read-to-understand-how-git-works)
* [How would git handle a SHA-1 collision on a blob?](http://stackoverflow.com/questions/9392365/how-would-git-handle-a-sha-1-collision-on-a-blob)
* [Where are tree hashes stored in git?](http://stackoverflow.com/questions/38176781/where-are-tree-hashes-stored-in-git/38178430#38178430)

# Mathematical Theory of VCS (version control software)

* [Accessible introduction to the categorical theory of patches](https://bosker.wordpress.com/2014/06/19/revisiting-on-editing-text/)  (the [original, incorrect version](https://bosker.wordpress.com/2012/05/10/on-editing-text/) was cited in the following bullet)
* [A Categorical Theory of Patches, by Mimram and Di Guisto](https://arxiv.org/pdf/1311.3903.pdf) -- less accessible introduction -- final conclusion (Thereom 20) is incorrect according to the previous bullet, I'm still not sure what I think about it
* [Homotopical Patch Theory](https://www.cs.cmu.edu/~rwh/papers/htpt/jfp.pdf) -- more recent paper citing Mimram and Di Guisto, how I know about Pijul

Some less useful sources:
* [Mathematical description of VCS](https://www.andres-loeh.de/fase2007.pdf)
* [Two of the same authors a few years later](http://www.staff.science.uu.nl/~swier004/Publications/versionControl.pdf) -- has really terrible abuse of notation -- Discussion section makes me feel unsettled that version control systems are so _ad hoc_

# Alternatives to git

* [Darcs](http://darcs.net/) -- The leading alternative, I think
* [Pijul](https://pijul.org/) -- Claims to Implement Mimram and Di Guisto's result