# User Commands

## Roll
### Usage: `/roll sides quantity`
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
### Usage: `/wishlist link`
The wishlist command allows a user to submit a link to their MTG card wishlist. GolemHeart will generate an embed using the provided link. The thumbnail will be set to the user's avatar image, and the footer image will be set to the server avatar image.
> **Example:** `/wishlist link:https://www.moxfield.com/decks/2bhAF3maxE6RHJPOFwlUAg`
>
> ![wishlist-example1](https://user-images.githubusercontent.com/7505105/142908995-0b757e5c-3eba-4b6d-b9aa-43e3345bda44.png)

The embed will be sent to a channel designated by an admin using `/setup wishlist` by a server admin. See the setup command documentation for more information.

# Admin Commands
These commands are only usable by server members with Administrator permissions.

## Setup
Documentation coming soon.