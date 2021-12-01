# User Commands

## Brew
**Usage: `/brew title strategy goals decklist private`**

The brew command is intended to be used to encourage users to brew/tune decklists together. It creates a thread with the decklist, strategy, and goals of the brewing session in an embed pinned to the top of the thread. Users can then invite their friends to the thread to discuss the deck. 

Using threads instead of channels has several benefits:
> It helps keep your general chat channel clear.  
> It eliminates the need for a "brew-hub" channel in most cases.  
> Threads only show on the Discord sidebar for users who are members of them.  
> Inactive threads timeout automatically.

All of these help to maintain a less cluttered interface for your server members. **Note:** The thread timeout period will always be set to the maximum allowable value, dependent on the server level.

> **Example:**  `/brew title:Test Brew strategy:Win games! goals:Have fun! decklist:https://www.moxfield.com/decks/GgK59zRiJkCQVrFsUU3LNw`  
>
> Example image coming soon.&trade;

The `private` parameter is an optional parameter that will create a private thread instead of a public thread. **Note:** Private threads are only available to servers boosted to level 2+. The parameter will be ignored on servers below the required level.  

The thread will be created in a channel designated by an admin using `/setup brew`. See the setup command documentation for more information.

## Flip
**Usage: `/flip call`**

The flip command returns heads or tails. 

> **Example:** `/flip`
>
> ![flip-example1](https://user-images.githubusercontent.com/7505105/142928380-cdb998f3-10b8-44f3-afcb-2ef2920a74db.png)

Users also have the option to call the flip if needed.
> **Example:** `/flip call:Heads`
>
> ![flip-example2](https://user-images.githubusercontent.com/7505105/142928526-277bad9c-c998-4e2f-833b-36c9ece824a2.png)

## Roll
**Usage: `/roll sides quantity`**

The roll command returns a random number between 1 and the number of sides.

> **Example:** `/roll sides:20`
>
> ![roll-example1](https://user-images.githubusercontent.com/7505105/142906375-07bb2e37-47e1-4497-a208-7e87d08c8668.png)

The optional quantity parameter is optional and allows selecting a value of 2, 3, or 4. If used, it will return that many results, as well as a total of all rolls. These results are displayed as disabled buttons.

> **Example:** `/roll sides:20 quantity:4`
>
> ![roll-example2](https://user-images.githubusercontent.com/7505105/142906972-f2e03222-4299-489e-8037-c4dd9bd7f391.png)

Each embed also includes a usage hint to help new users.




## Wishlist
**Usage: `/wishlist link`**

The wishlist command allows a user to submit a link to their MTG card wishlist. GolemHeart will generate an embed using the provided link. The thumbnail will be set to the user's avatar image, and the footer image will be set to the server avatar image.
> **Example:** `/wishlist link:https://www.moxfield.com/decks/2bhAF3maxE6RHJPOFwlUAg`
>
> ![wishlist-example1](https://user-images.githubusercontent.com/7505105/142908995-0b757e5c-3eba-4b6d-b9aa-43e3345bda44.png)

The embed will be sent to a channel designated by an admin using `/setup wishlist`. See the setup command documentation for more information.

# Admin Commands
These commands are only usable by server members with Administrator permissions.

## Setup
Documentation coming soon.&trade;