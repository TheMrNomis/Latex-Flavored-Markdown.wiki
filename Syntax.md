Most of the syntax is taken from the "vanilla" markdown, as explained by John Gruber, on [Daring Fireball](http://daringfireball.net/projects/markdown/basics)

#Headers

Headers are written as in markdown, using two separated ways, the hashes, and underlining.
##Hashes titles ("atx-style")
Simply prefix your title by one to seven hash-signs. The number of hashes will determine the level of your title.

examples : 

    #First-level title

    ###Third-level title

##Underline
First and second-level titles can be created by underlining your title by either a line of equals (first-level) or minus signs (second-level).

examples :

    first-level title
    =================

    second-level title
    ------------------

##Break title
A "break title" (sometimes calles "level-0 title") is a title separating two parts of a document (for example, a new part in a report, or a new slide in a slideshow). It does not exist in basic markdown, but is a great advantage in LaTeX (mainly for reports, where a new part creates a new blank page, and a page only dedicated to the title)

In LFM, it is created by enclosing a first-level title between (at least) eight minus signs (4 between the hash and the title, and 4 following the title)

example : 

    #----New Part----

#Paragraphs

As in "usual" markdown, and in LaTeX, a paragraph is defined by a few lines, and each paragraph is separated by one empty line.

For example :
> In the country of Westphalia, in the castle of the most noble Baron of Thunder-ten-tronckh, lived a youth whom Nature had endowed with a most sweet disposition. His face was the true index of his mind. He had a solid judgment joined to the most unaffected simplicity; and hence, I presume, he had his name of Candide. The old servants of the house suspected him to have been the son of the Baron's sister, by a very good sort of a gentleman of the neighborhood, whom that young lady refused to marry, because he could produce no more than threescore and eleven quarterings in his arms; the rest of the genealogical tree belonging to the family having been lost through the injuries of time.

> The Baron was one of the most powerful lords in Westphalia, for his castle had not only a gate, but even windows, and his great hall was hung with tapestry. He used to hunt with his mastiffs and spaniels instead of greyhounds; his groom served him for huntsman; and the parson of the parish officiated as his grand almoner. He was called "My Lord" by all his people, and he never told a story but everyone laughed at it. 

would lead to two paragraphs being displayed.

#Lists

Two lists are defined in Markdown, and LFM adds a third, in order to match the possibilities of LaTeX.
##Itemize
Itemize is just a "dumb" list, where you put a fews items following each other. It is achieved by starting your item paragraph with either an asterisk (`*`), a plus sign (`+`), or a minus sign (`-`).

So :

    * item 1
    * item 2
    * item 3

is a list, and will be translated into a LaTeX `itemize` environment :

    \begin{itemize}
        \item item 1
        \item item 2
        \item item 3
    \end{itemize}

##Enumerate
Enumerated lists are mainly the same as itemized lists, but each item is listed with a number, and your list follows an order. Enumerating items is done by starting your line by a number, followed by a dot.

Example :

    1. Item one
    2. Item two
    3. Item three

will be translated into a `enumerate` environment in LaTeX :

    \begin{enumerate}
        \item Item one
        \item Item two
        \item Item three
    \end{enumerate}

(note: LFM does not follow the numbering in the source file, and will always start by the number 1, then number 2, etc.)

##Description
Descripting lists are almost the same as `itemize`, but each item recieve a "title", for whom the rest of the item is a description.

It is created by using an item list, but with a colon between the title and its description

example :

    * Candide : main character of the novel
    * Pangloss : friend of Candide

will be translated by :

    \begin{description}
        \item[Candide :] main character of the novel
        \item[Pangloss :] friend of Candide
    \end{description}

##Notes about lists
###Paragraphs in lists
Items are not limited to one line. Therefore, you can put multiple paragraphs into an item. Simply indent the paragraphs by the column number of the first letter of the first line in your item.

example :

    * item 1
    * long item 2
      second line of the long item 2
      third line

      second paragraph (also in the long item 2)
    
    following paragraph (NOT in the list)

###Nested lists
You can add a sublist inside another list (and so on). Just indent the inside list by the indentation of the outside list plus at least two spaces (or a tab).

example :

    * item 1.1
    * item 1.2
      * item 1.2.1
      * item 1.2.2
    * item 1.3

Note : you can put more than 2 spaces (some prefer 4 spaces indentation). Just be sure to be consistent, because if you put a list indented by 0, followed by a list indented by 4, and juste after that, a list indented by 2, it will form a new list, at the same level as your 4-indented list.

It will be problematic if you need another 4-indented list, because it will be more indented than the first.

example :

    * item 1.1
    * item 1.2
        * item 1.2.1(1)
        * item 1.2.2(1)
      * item 1.2.1(2)
        * item 1.2.1(1).1
    * item 1.3

which will be translated as :

    \begin{itemize}
        \item item 1.1
        \item item 1.2
        \begin{itemize}
            \item item 1.2.1(1)
            \item item 1.2.2(1)
        \end{itemize}
        \begin{itemize}
            \item item 1.2.1(2)
            \begin{itemize}
                \item item 1.2.1(2).1
            \end{itemize}
        \end{itemize}
        \item item 1.3
    \end{itemize}

which will look something like that :

    - item 1.1
    - item 1.2
        - item 1.2.1(1)
        - item 1.2.2(1)
        - item 1.2.1(2)
            - item 1.2.1(2).1
    - item 3