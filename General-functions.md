#####WOW_strtokdelim
>* **Description:** Tokenize (separate into parts) a string with a delimiter.
>* **Parameters:** 
>  * `const string[]`: The string to tokenize. The string will not be changed when the function executes.
>  * `delimiter`: The delimiter (character) to tokenize the string with.
>  * `&index`: The index of the token (part) that should be returned, passed by reference.
>* **Return values:** A new string that holds the token.
>* **Notes:**
>  * The returned token length is limited to 21, because this include doesn't need more and this function is mainly only used internally. Additional characters will be cut off. If you want similar functionality, you should really use [sscanf](http://forum.sa-mp.com/showthread.php?t=570927) instead.
>* **Example usage:**

	new input[8 + 1], output[21 + 1], index;
	format(input, sizeof(input), "1a234a56");
	output = WOW_strtokdelim(input, 'a', index); //output will be "1"
	output = WOW_strtokdelim(input, 'a', index); //output will be "234"
	output = WOW_strtokdelim(input, 'a', index); //output will be "56"

#####WOW_DisplayReadableInteger
>* **Description:** Create a string that contains an integer with [thousands separators](https://en.wikipedia.org/wiki/Decimal_mark#Digit_grouping).
>* **Parameters:** 
>  * `amount`: The number to make readable.
>  * `separator`: The separator (character) to make the number readable.
>* **Return values:** A new string that holds the readable integer.
>* **Notes:**
>  * Digits after the [decimal mark](https://en.wikipedia.org/wiki/Decimal_mark) are not grouped.
>  * Digits are grouped by 3.
>* **Example usage:**

	new input[8 + 1], output[21 + 1], index;
	format(input, sizeof(input), "1a234a56");
	output = WOW_strtokdelim(input, 'a', index); //output will be "1"
	output = WOW_strtokdelim(input, 'a', index); //output will be "234"
	output = WOW_strtokdelim(input, 'a', index); //output will be "56"