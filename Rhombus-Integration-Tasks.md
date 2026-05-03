Add to this list and/or claim tasks here. "Claiming" can mean either that you're thinking about it an interested in discussing or actively work on it. Please claim a task in some way that would allow someone to contact you (such as a Discord username or a link to something with an email address). If you're interested in working on something and there doesn't seem to be active work just now, contact someone in "who".

| what    | who    | notes 
----------|--------|------
| data structures |    | beyond the built-in ones?
| gui     |        | mostly in place, missing pieces such as eventspaces
| math    |      | 
| plot
| web server |   | 

Tasks that are mostly done

| what    | who    | notes 
----------|--------|------
| paths   | [samphillips](https://github.com/samdphillips) | initial cut in place
| ports   |        | including some amount of `racket/port`
| filesystem   |        | including some amount of `racket/file`
| TCP & UDP | |
| strings |      | including some amount of `racket/string`
| regexp  | [Cooper](mailto:u1310898@utah.edu) |  in place
| serialization |  [mflatt](https://github.com/mflatt)  | in place
| contracts |      | more needed? `->` as an annotation is in place, at least
| resource management |   | `Closeable` and `Closeable.let`
| pict    | [mflatt](https://github.com/mflatt) | substantially complete
| slideshow | [mflatt](https://github.com/mflatt) | started
| JSON     | samphillips |
| URL & HTTP    | [mflatt](https://github.com/mflatt)  | started
| draw    |        | started
| command line     | [usaoc](https://github.com/usaoc) | a more composable approach than `racket/cmdline`
| date and time  |      | 
| SSL |    | 
| XML | @AlexKnauth, mflatt |
| `#%module-begin` |      | a way to make languages without resorting to `#lang racket/base`
| ffi | mflatt |
| concurrency |    | started
| memory management |   | weak references, etc.
| HTML | @AlexKnauth, mflatt |
| SHA-256 and such |    | 
| reflection & security |   |  started

Implementation Guidelines
-------------------------

Be cautious about dependencies. Instead of importing a Racket library with heavy dependencies to get something relatively easy to implement, it may be better to reimplement it in Rhombus.