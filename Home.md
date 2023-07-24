Regarding INC801, AJI mentioned that this issue is caused by an empty credit card number input in the frontend.
I checked the code, and it seems that the credit card number is only checked for emptiness when it onBlur.
If the user presses the TAB key to fill in the content, will they miss this required check?