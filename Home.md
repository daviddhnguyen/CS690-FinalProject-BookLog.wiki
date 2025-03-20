Welcome to the CS690-FinalProject-BookLog wiki!

## Scenario: A Day in the Life of Clara

*Morning*

Clara sits at her favorite café, sipping her latte and flipping through a novel she started last week. “I’ve read five books this month,” she thinks, but she’s not sure if she’s on pace to hit her yearly goal.

*Late Morning*

While chatting with her book club friends, Clara hears about several new releases. “You have to read this one next!” her friend says. Clara adds it to the long list of recommendations she’s scribbled in her journal, but she knows she’ll lose track of it soon.

*Lunch*

Over lunch, Clara scrolls through her bookshelf app to see what she owns. She realizes she’s accidentally bought duplicates of the same book before. “I need a way to track what I already have,” she mutters.

*Afternoon*

Later, Clara sets aside time to read, but she struggles to remember the key points of a book she finished last month. “If I had logged my thoughts, it would be easier to revisit,” she thinks.

*Evening*

As the day winds down, Clara reflects on her reading challenge. “I’ve made great progress, but I want a tool to track what I’ve read, what I own, and what’s next on my list,” she resolves.

## Business Requirement

Create a software that tracks reading progress against a set goal based on real user reading data, eliminates all accidental duplicate book buying, allows note taking for better material retention, and shows the next set of books the user can read.

## Use cases
### UC1: Track Reading Progress
  * [FR1: Reader can add book to their library](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/1)
  * [FR2: Reader shall mark the reading status of a book (Want to read, reading, read)](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/3)
  * [FR3: Reader can add start and completion date to a book](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/4)
  * [FR4: Reader can add reading goal based on a chosen frequency](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/5)
  * [FR5: System shall display reading progress based on user reading goal](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/6)
### UC2: Manage Book Collection
  * [FR6: Reader shall mark ownership status of book in library as (unowned, owned)](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/7)
  * [FR7: Reader can remove book from their library](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/8)
  * [FR8: System shall display all books in user library](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/9)
  * [FR9: System shall categorize books based on reading status and/or ownership status](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/10)
  * [FR10: System shall allow filtering books based on reading status and/or ownership status](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/11)
  * [FR11: System shall require users to authenticate with a username and password before accessing their personal data](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/12)
### UC3: Add Notes to a Book
  * [FR12: Reader can add, remove, and edit notes on any book in their library](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/13)
  * [FR13: System shall allow searching within book information and notes](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/14)

## Non-Functional Requirements
* [NF1: System shall have a user-friendly console interface for desktop](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/16)
* [NF2: System shall ensure data is securely stored and backed up to prevent loss of reading history and notes](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/17)
* [NF3: System shall use Google/Github single sign on authentication for user accounts](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/18)

## Constraints
* [C1: Use dontnet version 8 and produce console project as the user interface.](https://github.com/daviddhnguyen/CS690-FinalProject-BookLog/issues/19)