# hextostring.com

A comprehensive collection of web-based tools for hexadecimal conversions, string manipulation, and various text processing tasks. Visit the site at [hextostring.com](https://hextostring.com).

## Available Tools

### Hex Tools
- **Hex to String**: Convert hexadecimal values to readable text.  
  Example: Input `48656C6C6F20576F726C64` → Output `Hello World`

- **Hex Calculator**: Perform arithmetic operations on hexadecimal numbers.  
  Example: Input `A + 5` → Output `F`

- **Hex to Binary**: Convert hexadecimal values to binary representation.  
  Example: Input `1A3` → Output `000110100011`

- **Hex to Octal**: Convert hexadecimal values to octal numbers.  
  Example: Input `1F` → Output `37`

- **Hex to Decimal**: Convert hexadecimal values to decimal numbers.  
  Example: Input `FF` → Output `255`

- **Hex to RGB**: Convert hex color codes to RGB values.  
  Example: Input `#FF0080` → Output `rgb(255, 0, 128)`

- **Octal to Hex**: Convert octal numbers to hexadecimal values.  
  Example: Input `17` → Output `F`

- **Decimal to Hex**: Convert decimal numbers to hexadecimal values.  
  Example: Input `255` → Output `FF`

- **RGB to Hex**: Convert RGB color values to hex codes.  
  Example: Input `rgb(255, 165, 0)` → Output `#FFA500`

- **Base Converter**: Convert numbers between different bases (supports bases 2-64).  
  Example: Input `42` (decimal) → Output `2A` (hexadecimal)

- **IP to Hex**: Convert IP addresses to hexadecimal values.  
  Example: Input `192.168.1.1` → Output `C0A80101`

- **Hex to IP**: Convert hexadecimal values back to IP addresses.  
  Example: Input `C0A80101` → Output `192.168.1.1`

- **Hex to Ascii**: Convert hexadecimal values to ASCII characters.  
  Example: Input `414243` → Output `ABC`

### String Tools
- **String to Hex**: Convert text strings to hexadecimal values.  
  Example: Input `Test` → Output `54657374`

- **String to Bytes**: Convert strings to byte array representation.  
  Example: Input `Hello` → Output `[72, 101, 108, 108, 111]`

- **Bytes to String**: Convert byte arrays back to readable strings.  
  Example: Input `[72, 101, 108, 108, 111]` → Output `Hello`

- **String Sorter**: Sort lines of text in alphabetical order.  
  Example: Input `banana\napple\ncherry` → Output `apple\nbanana\ncherry`

- **Unquote String**: Remove URL encoding from encoded strings.  
  Example: Input `Hello%20World%21` → Output `Hello World!`

- **Escape String**: Add escape characters to special characters (e.g., single quotes, double quotes).  
  Example: Input `It's a test` → Output `It\'s a test`

- **Unescape String**: Remove escape characters from escaped strings.  
  Example: Input `It\'s a test` → Output `It's a test`

- **Convert Rows to Columns**: Transpose rows and columns in tabular text.  
  Example: Input `a,b,c\n1,2,3` → Output `a,1\nb,2\nc,3`

- **String to Uppercase**: Convert all characters in text to uppercase.  
  Example: Input `Hello World` → Output `HELLO WORLD`

### Remove Tools
- **Remove Duplicates**: Eliminate duplicate lines from text.  
  Example: Input `a\nb\na` → Output `a\nb`

- **Remove Duplicate Words**: Remove repeated words within a single line.  
  Example: Input `test test example` → Output `test example`

- **Remove Empty Lines**: Delete blank or empty lines from text.  
  Example: Input `line1\n\nline2` → Output `line1\nline2`

- **Remove Symbols**: Strip special symbols (e.g., !, @, #) from text.  
  Example: Input `Hello! How are you?` → Output `Hello How are you`

- **Remove Letter**: Remove a specific letter (case-sensitive) from text.  
  Example: Input `Hello World` with target letter `l` → Output `Heo Word`

- **Punctuation Remover**: Eliminate all punctuation marks (e.g., ,, !, ?, .) from text.  
  Example: Input `Hello, world! How are you?` → Output `Hello world How are you`

- **Remove Vowels**: Remove all vowel characters (a, e, i, o, u; case-insensitive) from text.  
  Example: Input `Hello World` → Output `Hll Wrld`

- **Remove Prefix**: Strip a specified prefix from the start of each line.  
  Example: Input `prefix_text1\nprefix_text2` with target prefix `prefix_` → Output `text1\text2`

- **Remove Diacritics**: Remove accent marks and diacritical symbols from characters.  
  Example: Input `café résumé` → Output `cafe resume`

- **Remove Space**: Delete all whitespace characters from text.  
  Example: Input `Hello World` → Output `HelloWorld`

- **Remove HTML Comments**: Strip HTML comment tags (`<!-- -->`) and their content.  
  Example: Input `<!-- This is a comment -->Sample text` → Output `Sample text`

- **Remove HTML Tags**: Eliminate all HTML tags (e.g., `<p>`, `<b>`, `<img>`) from text.  
  Example: Input `<p>Hello <b>World</b></p>` → Output `Hello World`

- **Remove Numbers**: Delete all numeric characters (0-9) from text.  
  Example: Input `abc123def456` → Output `abcdef`

- **Remove Text Between**: Remove content enclosed by specified delimiters.  
  Example: Input `start[remove_this]end` with delimiters `[` and `]` → Output `startend`

### Extract Tools
- **Extract Emails**: Extract valid email addresses from a block of text.  
  Example: Input `Contact us at support@example.com or info@site.org for help` → Output `support@example.com\ninfo@site.org`

- **Extract Image URLs**: Extract URLs pointing to image files (e.g., .jpg, .png, .gif) from text.  
  Example: Input `Text with <img src="banner.jpg"> and background: url('icon.png')` → Output `banner.jpg\nicon.png`

- **Extract IP Addresses**: Find and extract valid IP addresses (IPv4) from text.  
  Example: Input `The server uses IP 192.168.1.1 and DNS 8.8.8.8` → Output `192.168.1.1\n8.8.8.8`

- **Extract URLs**: Extract valid web URLs (http/https) from text.  
  Example: Input `Visit https://example.com/docs or http://site.org for more info` → Output `https://example.com/docs\nhttp://site.org`

- **Extract Zip Codes**: Find and extract postal/zip codes from text (supports common formats).  
  Example: Input `New York (10001), London (SW1A 1AA), Paris (75001)` → Output `10001\nSW1A 1AA\n75001`

- **Extract Phone Numbers**: Extract phone numbers (supports common formats with dashes/parentheses) from text.  
  Example: Input `Call 555-123-4567 or +1 (800) 555-7890 for support` → Output `555-123-4567\n+1 (800) 555-7890`

- **Extract Text Between**: Extract content enclosed by specified delimiters.  
  Example: Input `start[extract_this]end` with delimiters `[` and `]` → Output `extract_this`

- **Extract Hex Colors**: Find and extract valid hex color codes (with/without #) from text.  
  Example: Input `Use colors #FF0000 (red), #336699 (blue), or FFFFFF (white)` → Output `#FF0000\n#336699\nFFFFFF`

### Modify Tools
- **Number to Words**: Convert numeric values to their written word representation.  
  Example: Input `123` → Output `one hundred twenty-three`

- **Commas Between Numbers**: Add commas as thousand separators to large numbers.  
  Example: Input `1234567` → Output `1,234,567`

- **Add Text to Each Line**: Prepend or append custom text to every line of input.  
  Example: Input `line1\nline2` with prepend text `prefix_` → Output `prefix_line1\nprefix_line2`

- **Keep First Characters Of Each Line**: Retain only the first N characters of each line (N = user-specified number).  
  Example: Input `example` with N=3 → Output `exa`

- **Keep Last Characters Of Each Line**: Retain only the last N characters of each line (N = user-specified number).  
  Example: Input `example` with N=3 → Output `ple`

- **Keep Characters Of Each Line**: Retain characters within a specified range (e.g., 2-4 = 2nd to 4th characters) of each line.  
  Example: Input `example` with range 2-4 → Output `xam`

- **Convert Text with Commas to Lines**: Split comma-separated values into individual lines.  
  Example: Input `a,b,c` → Output `a\nb\nc`

- **Convert Text with Lines to Commas**: Join multiple lines of text into a single comma-separated string.  
  Example: Input `a\nb\nc` → Output `a,b,c`

- **Prefix Suffix**: Add a custom prefix and/or suffix to the input text.  
  Example: Input `test` with prefix `pre_` and suffix `_suf` → Output `pre_test_suf`

- **Keep Or Remove Lines Containing**: Keep or remove lines that include a user-specified keyword.  
  Example: Input `apple\nbanana\ncherry` with keyword `an` (set to "keep") → Output `banana`

- **Trim Text**: Remove leading and trailing whitespace from text.  
  Example: Input `  Hello World  ` → Output `Hello World`

### Special Effects Tools
- **Backward**: Reverse the order of characters in text.  
  Example: Input `Hello` → Output `olleH`

- **Binary to String**: Convert binary values (space-separated or continuous) to readable text.  
  Example: Input `01001000 01100101 01101100 01101100 01101111` → Output `Hello`

- **Bold Text Generator**: Convert text to bold Unicode characters.  
  Example: Input `Hello` → Output `𝐇𝐞𝐥𝐥𝐨`

- **Bold Gothic Text**: Convert text to bold Gothic-style Unicode characters.  
  Example: Input `Hello` → Output `𝕳𝖊𝖑𝖑𝖔`

- **Bold Italic Text**: Convert text to bold-italic Unicode characters.  
  Example: Input `Hello` → Output `𝑯𝒆𝒍𝒍𝒐`

- **Bubble Text Generator**: Convert text to bubble-style (circled) Unicode characters.  
  Example: Input `Hello` → Output `Ⓗⓔⓛⓛⓞ`

- **Bold Cursive Text**: Convert text to bold cursive-style Unicode characters.  
  Example: Input `Hello` → Output `𝓗𝓮𝓵𝓵𝓸`

- **Wide Text**: Convert text to wide (full-width) Unicode characters.  
  Example: Input `Hello` → Output `Ｈｅｌｌｏ`

- **Upside Down Text**: Convert text to upside-down Unicode characters.  
  Example: Input `Hello` → Output `ollǝH`

- **Snake Case Converter**: Convert text to snake_case (all lowercase, spaces replaced with underscores).  
  Example: Input `Hello World` → Output `hello_world`

- **Reverse Words**: Reverse the order of words in a sentence (preserves spaces).  
  Example: Input `Hello World` → Output `World Hello`

- **Pascal Case Converter**: Convert text to PascalCase (no spaces, each word starts with uppercase).  
  Example: Input `hello world` → Output `HelloWorld`

- **Outline Text Generator**: Convert text to outline-style Unicode characters.  
  Example: Input `Hello` → Output `Ｈｅｌｌｏ`

### Generator Tools
- **Random Color Generator**: Generate random valid hex color codes.  
  Example: Output `#3A7B9D` (output varies randomly)

- **Random Email Generator**: Generate random but valid-looking email addresses.  
  Example: Output `kf492@example.com` (output varies randomly)

- **Random IP Generator**: Generate random valid IPv4 addresses.  
  Example: Output `173.245.198.76` (output varies randomly)

- **Random MAC Address Generator**: Generate random valid MAC addresses (with standard separators).  
  Example: Output `00:1A:2B:3C:4D:5E` (output varies randomly)

- **Random Case Generator**: Randomly change the case of each character in text.  
  Example: Input `hello` → Output `HeLLo` (output varies randomly)

- **Random String Generator**: Generate random strings (supports custom length and character types: letters, numbers, symbols).  
  Example: Output `x7Kp9Qr2` (output varies randomly)

All tools are available online at [hextostring.com](https://hextostring.com) - no installation required!
