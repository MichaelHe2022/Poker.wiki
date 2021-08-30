**Overview:**

This is one of my Summer 2021 projects that implements the game of Texas Holdem. Each player starts with 2 "hole" cards from a standard deck of 52 playing cards. 5 "Community" cards from the deck are placed on the poker table, and each player tries to combine their 2 "hole" cards with the 5 community cards to make the best 5 card hand. The player(s) with the best 5 card hand is the winner. For full details on the game, visit https://en.wikipedia.org/wiki/Texas_hold_%27em.

**Objective/Goal:**

My objective for this project is to apply the various algorithms I have learned towards designing this game. This game will focus on utilizing some of the common sorting algorithms (Quicksort, Mergesort, Radixsort, etc.) to sort hands and determine the winner. 

**Implementation/Class Descriptions:**

The following information describes the class implementations and functionality.

**1. Card Class**
   
   The Card class resembles a typical playing card you would see in real life. Each card object has a String Suit and a String Value. As an example, the 
   Ace of Spades would have a Suit of "S" and a Value of "A".    

**2. Deck Class**
 
   The Deck class resembles a standard deck of 52 playing cards. For each of the four suits (Spade, Heart, Diamond, Club), there will be a card from 2-10 
   and from Jack-Ace

   > **A. Shuffling**
   
   > > While Java Collections does contain a shuffle() method, I chose to implement it from scratch in order to improve my own understanding. A simple 
> >    approach to shuffling an array of values would be to create a temporary copy of the original. Then, using a randomizer, a random value from the 
> >    original would be copied to the temporary, and the value would then be removed from the original array. Repeating this process n times (length of 
> >    original array) would result in a time complexity of O(N^2).

> >    For the sake of efficiency, I chose to implement the Fisher-Yates Algorithm instead. The Fisher–Yates shuffle Algorithm iterates backwards through the 
> >    array starting at the last index. At every index i, it will generate a random number j, where 0 <= j <= i, and swaps the values at index i and j. 
> >    Iterating from the last index down to 0 results in a O(N) time complexity, which is more efficient.


**3. Player Class:**

The Player class consists of the bulk of the project. Each Player has a hand, represented by a List of Card objects, and a score that is determined by 
evaluating the player's hand.

> **A. Sorting the Hand:**

> >  In order to evaluate a player's hand for combinations like straights and pairs, we must first have a method to sort the 5 cards by their card value. For face cards, a Jack will represent a integer value of 11, Queen for 12, King for 13, and Ace for 14.

> > Diving into my method for sorting a Player's hand, common sorting algorithms include Mergesort and Quicksort that  have an average runtime of 0(n log n). However, we can take advantage of the fact that card values are uniformly distributed (each card has an equal probability of showing up in the player's hand) and utilize bucket sort, which has an average time complexity of 0(n + k) where k is the number of buckets formed.

> > > **Bucket Sort:**

> > > > While counting sort is typically used for integer values, we cannot use counting sort here since each card has a suit string attached to its integer value. Bucket sort is an algorithm that distributes each of the unsorted elements into individual groups called buckets. Each of the buckets are then individually sorted and then concatenated together to form the final sorted array. To determine which bucket an element would belong in, a hashing method is typically used. For example, if we were sorting 10 numbers in the range from 1-100, a way to distribute the numbers would be to form buckets based on the 10's digit. Numbers such as 23, 27 would go into bucket 2, 33 would go to bucket 3, etc. 

> > > > In our case, we have 5 cards coming in to be sorted, and the value of the cards range from 2-14, so we can create 5 buckets and distribute the values using our hashing equation (see code in Player.java). We can then sort each of these buckets using insertion sort. While insertion sort has an average runtime of 0(n^2), it works well here since we only have an input of 5 objects with values ranging from 2-14.  

> **B. Scoring the Hand:**

> > Now that we have a way to sort our cards, we can now determine the best possible hand. We start by setting our score to value of our highest card. We have 7 cards in total (2 hole cards + 5 community cards), and must create the best 5 card combination. The total number of possible hands is 7 Choose 5 = 21 different combinations. We can iterate through the 21 combinations, and for each combination, we first sort the 5 cards. We can then check if our sorted cards contain a poker combination, starting from the highest rank hand to the lowest. For more information on poker hands, go to https://en.wikipedia.org/wiki/List_of_poker_hands

**4. Table Class:**

The Table class represents the poker table. It is responsible for dealing the 2 hole cards to each player and dealing the 5 community cards that each player can use. It then takes the scores of each player and determines the winner.

> A. Determining the Winner

> > We determine the winner by looking at each of the scores from the different players. We can differentiate between players all having pairs by adding the value of the number to the pair. For example, the score for having a pair is 100 points. For example, if one player has a pair of 9's, then their score is 109. If another player has a pair of 3's, then their score is 103. This way, we can differentiate between players having the same type of combination. After all of the scores are compiled, we can see which player(s) have the highest score, and declare them the winner.






