# Lab 14 Refactor Report

## Summary of Redundancy

In my original CSS, I noticed that some values were repeated, like the 8px border radius used on both the button and the card. I also noticed that the section styling could be made more reusable instead of only styling the section element directly.

## Which variables provided the most value?

The spacing and color variables provided the most value because they helped keep the design consistent and made the CSS easier to update.

## Where did reuse improve clarity vs hurt readability?

Reuse improved clarity with the button, card, and section styles because each class had a clear purpose and was still easy to understand.

## Did the AI suggest anything you strongly disagreed with? Why?

I disagreed with making the CSS too abstract because this is a small project, and adding too many extra classes could make it harder to follow.

## How would this refactor help a team of 5 developers?

This refactor would help a team of 5 developers because everyone could use the same variables and reusable classes instead of writing different styles for the same things.

## Final Reflection

This refactor helped me understand that improving CSS is not only about changing the design, but also about making the code easier to maintain.