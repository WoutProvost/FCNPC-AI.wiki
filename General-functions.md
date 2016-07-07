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