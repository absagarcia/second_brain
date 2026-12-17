# Only Rust, Go, and C++ Will Survive. Burn the Rest.

- Autor: Jan Kammerath (Medium)
- Publicado: ~2026-12-05 ("5 days ago" al pegarlo; 1.5K claps, 137 comentarios)
- Pegado por el usuario: 2026-12-10, con la instrucción "haz un carrusel de esto"
- Las imágenes del artículo no se conservaron; solo el texto.

---

The latest security issues in PHP and Node.js are just the tip of the iceberg, the precursor to the end of an era of multilingual programming. C# and Java have long become the new COBOL. Python is essentially just a CUDA wrapper for those who don't know how a computer works, and are thus afraid of writing for the NVCC. All these baby languages were built to make programming easier and faster, to attract more programmers and make it easier for these newbies to write software. Goodbye, it's no longer needed.

I'm writing Rust, Go, and C++ code like I've never written them before. Simply because it's become the right choice. The reason I used languages like Python, PHP (long, long time ago) and Node.js was simply that I was faster writing them, and built products much faster with them than I would with C++, Rust or Go. Building really fast was the entire purpose of these compromised languages. With modern compilers and AI assistants, that's no longer the case, and thus these languages aren't needed anymore.

That's the reason why you see more and more "frameworks" jumping ship and desert over to Go and Rust. Laravel Rust and Next.js Go aren't bold experiments, they're a natural consequence. Say goodbye to ye olde beloved programming language, unless its Rust, Go, or C++.

## App obesity is a problem now

"JavaScript everywhere" through Node.js comes at the hefty price of toolchain and execution obesity. An endless amount of NPM modules, carelessly imported, is thrown onto an interpreter that operates at not even 10% the runtime performance of the average C++, Rust or Go code. We, the programming community, accepted these obese applications, because they would make our lifes easier. They made programming faster, sometimes safer. Safer, not because the languages were safer, but because we would make fewer mistakes with them. In a time in which smart pointers weren't a thing in C++, and most of the code was written entirely by hand.

Now, Claude, Gemini, Grok, GPT & Co are writing most of the code. They don't accidentally forget a semicolon or an asterisk for a pointer like we imperfect humans do. Sure, they make mistakes even when being told to "make no mistakes" 🤪 But they're making far fewer mistakes than we humans do everyday, and they're much faster. Modern C++ compilers, and the Rust and Go compiler are just adding to that. Compilers have never been easier, safer and faster in history. The AOT compilers won.

## Java and C# have became zombies

I'm tired of writing about Java and C# being nothing more than zombies. The result of me writing this is always a monstrous backlash from the Java and C# communities, or what's left of them 👹. None of these backlashes, the past 10 years, have brought these languages back. At least the debate about them being a framework or a library is finally sorted, because the answer is "no one cares".

C# and Java have become irrelevant, except in some hidden basement of some corporate juggernaut that still secretly runs and relies on yesteryear's technology. These languages are framework bloat infested with security vulnerabilities that are now being discovered with abliterated AI models, at a pace that'll make it next to impossible to fix them all. They're the new COBOL for a while now. They're not bad, they had their prime, but that era was gone a couple of years ago already.

It was an era in which we welcomed framework bloat because it would make us build products faster than with C++. But then Go appeared, then Rust, and then Agentic Coding became what it is today, and all the hassle of writing really good Rust code is now a thing of the past. I haven't seen a single project in the past 6 months that seriously considered C# or Java.

## SQL is dead for over a decade already

Database godfathers preached it years ago that the universal use case for relational databases no longer exists. The tooling is horrible, performance can't keep up with key-value-stores, and a lot of people finally came to the realization that ACID compliance isn't needed in 90% of the use cases out there. In fact, in many cases, you don't want it at all, you want the eventual consistency for the performance and cost benefit that comes with it.

A ton of people just grab Postgres or MariaDB without even evaluating storage options for their apps. And then it's surprised Pikachu all over the place when their cost go through the roof while runtime performance takes the opposite direction downhill. The only reason where RDBMS still work is when you don't know the access patterns. That's almost exclusively only the DWH domain, i.e. BI and basically anything that Snowflake does.

The bookshelf behind me is stuffed with SQL and RDBMS books, like that of anyone who worked in software through the early 2000s. MySQL, MSSQL, Oracle 9i, 10g, PL/SQL, T-SQL, and RDBMS monstrosities that handle absolutely every business logic in beautifully orchestrated procedures, functions, triggers, views. Trust me, I loved everything of it, and I knew exactly when to quit, and that was over 10 years ago when CosmosDB, DynamodDB, Cassandra etc. became mainstream solutions.

Today? Today, you use a custom tailormade storage implementation for exactly the use case you have, because you can finally write it, and more importantly also maintain it. The future of off-the-shelf database solutions isn't too bright, and SQL's is even worse. It's dead.

## Don't even touch JS, TS, Ruby, or PHP

JavaScript is back! Back to where it belongs; tucked away in the browser to make websites go bling bling. If they need to become serious web apps, then it's WASM with Go, Rust or C++ again. TypeScript was never alive, so is it even worth mentioning here, or have you fallen for the TypeScript hype? A hype that, to this date, I don't even know when, how and where it surfaced. The language made no sense from the beginning. It came to late, didn't really solve any of JavaScript's problems (can they even be solved?), and in the end it was just another bloat added to the insufferable JS bloat.

React was a great framework when it appeared, but gained weight so rapidly that a lot of people lost complete track of it. The debates about state management, component models, the back and forth let a lot of people, who aren't full time React nerds, just dump it altogether. React died during the 2020 overhiring when your local Barista either learned WordPress with PHP or React with JS in a coding bootcamp funded by a weird government program no one will ever know the funding sources of.

Yes, I know there's Bun, Deno, TypeScript, or whatever other obscure compiler, transpiler, or whatever Frankenstein monster someone invented to "fix JavaScript". There's two problems to it; a) none of these "compilers" are as mature as the Go, Rust or C++ compilers are; and b) JavaScript cannot be fixed, it's like a meth addicted girlfriend, it needs to change its entire existence to be able to live a normal life, and that takes a lot of time, and it won't be the same as it was before. For humans, the time is well invested, for computer programming languages it isn't. Just dump it.

DHH buried Ruby, and switched to Rust, which is more a sane Captain Obvious move than an AI pilled crazyness. Ruby and PHP are both interpreted languages, extremely slow, with a runtime environment that has tons of security vulnerabilities buried deep inside. PHP2Shell was just the final nail in the already fully nailed coffin of the language. I wrote PHP, and a lot of it, and I loved it, and it was great, back in 1998. When you wrote a PHP module in C for Linux in the early 2000s, you were the champ. When you do that today, and it's not for a legacy migration project, you're being sent to the therapist. No one picks Ruby or Rust for new projects. No one.

## Kotlin and Swift are ngmi

Kotlin is the Android language, and Swift is the Apple language. They're special purpose gatekeepers in an era where multiplatform is the norm. Multiplatform app development meant React Native, Apache Cordova, or Flutter with Dart. If you had highly skilled larger developer teams for top tier apps, multiplatform was always shared libraries with all the application logic, and then the UI code in Kotlin for Android, and Swift for Apple.

The problem now? Everyone has highly skilled agents that can do exactly that for you. The result is every modern app having a Rust core shared across platforms as *.dylib (Dynamic Library) on iOS and an *.so (Shared Object) on Android. Kotlin and Swift do the bare minimum, which is only just the User Interface, and maybe some exclusive system libraries.

If you follow me a little longer here on Medium, you know how much of a fan of the Swift language I am, and how much I use it, and you know how often I had to write C++ interfaces for Swift. Kotlin and Swift will survive as long as they are the gatekeepers for Android and iOS. As soon as that wall is teared down, they're numbered. It'd be sad to see Swift go, but if that's the way forward, than we'll have to accept it.

## Python is no longer production ready

Python is great for Machine Learning and AI, on your own computer, and purely for prototyping. As soon as you need to deploy it in production you're doomed. It's a nightmare to operate a Python application, and it's become totally pointless in production environment. Agentic Coding models excel at Python like no other language, maybe Rust is coming close.

When experienced professional teams want to deploy Python AI and ML workflows in production, they rewrite them in Rust or C++. Go isn't suited because it lacks many of the necessary libraries, and the GC is in the way. Today, you don't need an experienced professional team, because Opus 5.5 and Gemini 4 Hydrogen can write your Python workflows, and they can write them in Rust again, too. Within minutes, not hours or days.

Deploying Python to production was commercially feasible when rewriting in Rust or C++ was not an option, because it was too time consuming or too expensive to do. But that too is a thing of the past now. Python is purely a prototyping language now.

## Honorable discharges

The following programming languages are also being honorably retired from service, with an honorable mention and a "Thank You" for their service: C (too old, too unsafe), Haskell (why tho?), OCaml, Elixir, Erlang (Advantage over Rust and C++ vanished), Scala (was it even ever alive?), R (niche special purpose without a purpose anymore), Julia (purpose lost).

Shell scripting (i.e. Bash scripts) exist, because it was faster to write a shell script than to set up your compiler toolchain. If Rust's cargo is too much weight for you, which is a fair argument, then Go's package management is a welcomed relief. Both of them fixed the issues that C and C++ have, and that were the reason shell scripting became so large. Just build yourself a fast and lightweight binary instead of a shell script.

Assembly will always exist, but even the most qualified programmers, and the most advanced Agentic Coding models are rarely able to squeeze a noticable performance advantage out of it when compared to the Rust or C++ compilers. They're just so good now that there's only very few and rare use cases left for ASM.

## Farewell

We're witnessing a programming language massacre live, caused by AI and Agentic Coding. All these cute C-style languages were invented to make our lifes as programmers easier, to make us faster and more productive, so solve problems we were always causing. But now, it's the agents doing that, and they're not making our dumb human mistakes all the time. They don't struggle with concentration after writing 5,000 lines of Rust code.

Why would you want an agent to write a multiplatform desktop app in HTML, CSS and JavaScript? It's totally pointless, just write it in Rust, Go or C++, and cross compile. There's dozens of libraries for you to chose from. It sounds entertaining to call it a massacre, but in reality it's really a cleanup. AI changed the way we build software, and it makes thousands of tools obsolete, especially all the "entry level" or "build fast" programming languages and frameworks. And it doesn't even end there. Why do you need Apache, Nginx, Varnish, and all these other off-the-self HTTP solutions? You'll hardly use 20% of their features, the majority goes unused, but will eat system resources. Just write the entire solution in a Rust or Go package.

All the excess weight of software engineering is now being discarded onto the junkyard of programming. When the garbage truck comes to collect the trash bin, it is better not to be sitting inside it.

Embrace the future, don't fight it.

Thank you for reading. Jan

All my articles are handicraft, handwritten by me. By reading and sharing my articles, you support my work and you support real human authorship.

I'm a software business owner from Germany, worked in various CTO roles, an active programmer in C++, Go, Swift and passionate technology enthusiast. [...]
