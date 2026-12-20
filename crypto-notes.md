# Learning Cryptography Through Cryptopals

&nbsp;

## Reflection
**Thoughts on Cryptopals**
For my cryptography independent study, I went through the first 2 sets from the cryptopals cryptography challenges. These challenges give a lot of freedom by not specifying how to acheive certain goals, it just tells you the input and the expected output from your code. This means you get to use whichever coding language is most comfortable to you and come up with your own ways of solving the challenges. 

I believe these challenges are a great way to break down complex cryptography principles into small steps. Some of the challenges in the first set feel very easy but they build a very strong foundation for concepts that are tackled in later sets. Cryptography is very complicated and cryptopals gives you a place to start rather than getting lost in all the complexities. The challenges also feel like small puzzles that are overwhelmingly difficult which adds an element of fun. The challenges build on top of each other in a very satisfying way and there is a healthy amount of repetition between the challenges that help cement difficult topics. They ramp in difficulty but they never feel impossible to complete. Throughout the challenges you also build functions that get reused in later challenges which adds to the feeling of challenges building on each other. It doesn't feel like any of the challenges are concepts that you touch on once and never revisit again. Overall, I had a great time going through the cryptopals challenges. It was a lot of fun and very rewarding to complete.

&nbsp;

**Thoughts on AI Usage**
Throughout the cryptopals challenges, I used AI very heavily as a tool to help me understand concepts and give me pointers when I got stuck. I believe cryptopals has some gaps in the explainations that AI helps fill. On the other hand, there are downsides that come with using AI. The AI usage really depends on what you want to get out of these challenges. 

My goal for this project was to not spend a lot of time getting lost in syntax and difficult solutions. I wanted to understand basic cryptography principles and get some hands on experience solving challenges even if I got some help with the challenges. The cryptopals website doesn't explain very well how the challenges tie into read world scenarios so the AI is a good gap filler for that. I was able to understand better why I was doing the things I was doing and how it would tie into later concepts. My AI also gave me quick references to helpful functions so I did not have to spend the time reading through documentation to understand what would help me the most. I really appreciated that part of it because I have a hard time finding the right tools for the jobs and that can demotivate me entirely so the AI removes that friction for me. It also worked very well for my goals because I never felt extremely frustrated because when I got really stuck, I could ask the AI to review my code and explain what needed to be changed. That allowed me to be more focused on the overall learning rather than figuring out edge cases and small bugs.

The downside of using AI is that the challenges were less challenging because I had help whenever I needed it. If you are doing these challenges as a way of building your problem solving ability, AI would not be the best tool to use in that circumstance. Especially as the challenges get harder, it feels more tempting to have AI explain how to solve problems rather than figuring out everything from scratch. That isn't neccessarily a bad thing, just depends on what you are trying to get out of these challnges.

&nbsp;

**Notable Challenges**
- Challenge 3: The most interesting part about this challenge is devising a scoring method to determine whether a decrypted message is english plaintext. It makes you think about how you can tell that a message is correct when using brute force to decrypt.
- Challenge 6: Builds on previous challenges but introduces a new concept of keys being longer than 1 character. You learn how to figure out the key size using Hamming Distance and then use previous functions to figure out each character of the key.
- Challenge 7: Very easy challenge but it is the first introduction of cryptography libraries which are very important to know later on
- Challenge 10: You build CBC mode from scratch which builds a strong understanding of how CBC mode works.
- Challenge 12: This is the first instance of breaking actual AES cryptography protocols. You create an oracle and break ECB encryption by sending repeat calls to the oracle. This was very difficult but also the most rewarding challenge because you are breaking real encryption.
- Challenge 16: This challenge shows that even if you cannot break the encryption by figuring out the key, you can take advantage of bit flips in CBC to inject messages into the ciphertext. The challenge was conceptually hard to understand but it builds a strong understanding of how CBC dependencies work 

&nbsp;

## Set 1
### Challenge 1
**Goal:** Write a function that takes the hex string given and produce the matching base64 string. (hex string -> raw bytes -> base64 string)
- It's impoortant to only work on raw bytes since cyphers work on the bytes themselves (ex. XORing two hex strings will produce garbage but XORing the bytes they represent gives the correct answer.)
- Some numbers to remember:
    - 8 bits in a byte
    - Hex: each byte is 2 characters (4 bits per character)
    - Base64: every 3 bytes is 4 characters (6 bits per character)\
- Useful Python tools:
    - `bytes.fromhex(s)`: turns hex string into a bytes object
    - `base64.b64encode(b)`: turns bytes into base64 (returns bytes)
    - `.decode()`: turns result into a string
    - `bytes.hex()`, `base64.b64decode()`: do the opposite of above, useful for checking work

&nbsp;

### Challenge 2
**Goal:** Write a function that takes 2 equal length buffers and produces the XOR
- Useful Python tools:
    - `^`: performs the XOR function
    - `bytearray()`: mutable bytes that supports .append(int)
    - `.hex()`: converts bytes into hex

&nbsp;

### Challenge 3
**Goal:** Given a hex string that has been XORed with a single character, figure out that character and decrypt the message
- Devise a scoring method for english plaintext to see which one is a real message.
- There are 256 possible values for a single byte
- Useful Python tools:
    - `dict()`: makes an empty dictionary
    - `d[key] = value`: to make new key or update key value
    - `.decode(errors="replace")`: Makes it so an unknown characters get replaced with � instead of breaking
    -`chr(int)`: turns a single byte-int into a character
- Scoring for Plaintext:
    - +1 for alphabet characters and space
    - -1 for byte > 127: anything above 127 isn't commonly used characters
    - -1 for byte < 32: anything below 32 is non plaintext stuff

&nbsp;

### Challenge 4
**Goal:** Given a file with 327 encrypted hex strings (60 characters) with exactly 1 encrypted with single-byte XOR, find the string with the single-byte XOR encryption.
- Rough outline:
    - Seperate the file into lines
    - For each line, perform what challenge 3 was designed to do
    - Compare all the lines and extract the one with the highest score
- Useful Python tools:
    - `with open("FILENAME") as f:`: opens the file and closes it when code is done
    - `for line in f:`: iterates over each line
    - `.strip()`: removes the \n from a line
    - `from ... import ...: allows reuse of functions from challenge 3

&nbsp;

### Challenge 5
**Goal:** Encrypt a long message with a repeating key XOR.
- In repeating-key XOR, each byte of the key will be sequentially applied to each byte of the plaintext (aka Vigenere cipher in XOR form)
- it is weaker because the repeating key... repeats
- Useful Python tools:
    - `.encode()`: turns plaintext into bytes
    - `.hex()`: turns result into a hexstring

&nbsp;

### Challenge 6
**Goal:** Take a file that has been encrypted with repeating key XOR and decrypt it
1. let KEYSIZE be the guessed length of the key (2-40)
2. Write a function to compute the Hamming Distance (# of differing bits) between two strings
3. For each KEYSIZE, find hamming distance between the first and second KEYSIZE worth of bytes and divide by KEYSIZE to normalize (or take more blocks and average the distances for more accuracy)
    - `cipher[n*keysize:(n+1)*keysize]` will give the n-th byte block.
4. The KEYSIZE with the smallest hamming distance is probably the keysize
5. Break the ciphertext into blocks of KEYSIZE length
6. Transpose the blocks: make a block that is the first byte of every block, block that is the second byte of every block, ect...
7. Solve each block as if it was single-char XOR
8. For each block, the single byte XOR key with the highest score is the XOR key for that block.
- Useful Pythol tools:
    - `base64.b64decode()`: turns base64 into bytes (use to decode the whole file before proceeding)
    - `(a ^ b).bit_count()`: returns the number of differing bits. `.bit_count()` returns the number of bits that are 1, when a and b are XORed, differing bits will output as 1.
    - `zip(a, b)`: pairs up bytes of a and b 
    - `data[i::k]`: returns every kth element starting at i (useful for transposing step)
- Takeaways: using hamming distance is an interesting way to compare different key lengths. It works because each byte will have similarities if it is encrypted with the same letter. you can try different key lengths and figure out what length makes the bytes most similar. Then we can apply methods we already used before to find the key and decrypt.

&nbsp;

### Challenge 7
**Goal:** Take a base64 file that is encrypted with AES-128 in ECB mode and decrypt with the given key.
- AES only encrypts one 16 byte block, the mode defines how to handle longer messages
- ECB mode encrypts each block independently with the same key (it's not secure due to repetition)
- Useful Python tools:
    - crypto library is required. pycryptodome is a good option
    - `AES.new(key, AES.MODE_ECB)`: creates a cipher object (usually named cipher)
    - `.decrypt(ciphertext)`: Used on the cipher object, returns plaintext in bytes
- Takeaways: basic decryption is easy with pycryptodome

&nbsp;

### Challenge 8
**Goal:** In a file full of hex-encoded ciphertexts, figure out which one is encrypted with ECB.
- ECB is deterministic, the same 16-byte block always produces the same 16-byte ciphertext
- Real data has a lot of unintentional repetition such as formatting with padding and headers.
- Split the lines and strip them like challenge 4
- Split each ciphertext into 16-byte blocks and count how many are duplicates
- Useful Python tools:
    - `bytes.fromhex()`: to get bytes from the hex
    - `set()`: removes duplicates, subtract from original to get # of duplicates
- Takeaways: Repetition makes ECB easy to detect but it still is hard to crack since its encrypted with AES. Without the key, there are far too many possibilities to realistically be able to brute force. This challenge just shows how you can see where plaintext is repeated in ECB

&nbsp;

## Set 2
### Challenge 9
**Goal:** Write a function that pads a byte string to a given block length
- AES only works on full 16 byte blocks so the number of missing bytes gets padded. If the plaintext is exactly 16 bytes, add a full block of padding.
- Padding has to be reversible, so each byte of padding will have a value equal to the number of bytes padded. A depadding function can just read the last byte and know how much padding to remove
- Useful Python tools:
    - `bytes([n])`: a single byte with the value n. (`bytes(n)` would be incorrect and gives n zero bytes)
    - `bytes * int`: repeats a byte string
    - `+`: to concatenate bytes

&nbsp;

### Challenge 10
**Goal:** Build CBC mode on top of single block ECB and decrypt the given file using the key "YELLOW SUBMARINE" and an IV of all zero bytes without using the library's CBC mode
- Encrypting with CBC: XOR each plaintext block with the previous ciphertext block and AES encrypt the result. For the first plaintext block, use the IV (Initialization Vector)
- Decrypting with CBC: AES decrypt every block then XOR it with the previous blocks ciphertext (or the IV for the first block)
- EBC had patterns because identical blocks ecrypted identically. This will help reduce the pattern.
- Useful Python tools:
    - `AES.new(key, AES.MODE_ECB)`: Creates a new cipher object
    - `.decrypt(ciphertext)` and `.encrypt(plaintext)`: use on the cipher object to decrypt and encrypt the text
    - `bytes(n)`: returns n zero bytes (used for the IV)
    - `base64.b64decode()`: turns the file data from base 64 to raw ciphertext

&nbsp;

### Challenge 11
**Goal:** Build an oracle and a detector. The oracle will take plaintext and append 5-10 random bytes before and after the plaintext (different count for each side), then encrypt it under a random 16-byte key and will randomly choose ECB or CBC (CBC IV will be random). The detector will call the oracle then decide whether ECB or CBC was used.
- The detector should also record what mode it chose to confirm correctess of the detector. (the detector should not have access to the chosen mode)
- Real data is rarely just the plaintext itself due to headers, cookies, tokens and other fillers. The added bytes before and after the plaintext is supposed to mimic that.
- The detector gets to decide what plaintext gets to be sent to the oracle so it makes sense to choose something where any repetition would be extremely obvious (I used `b'A' * 48`).
- If there are ANY repeat bytes at all the detector will know its ECB, otherwise it is CBC. This is because the chance of a repeat in CBC is extremely low (1 / 2^128)
- Useful Python Tools:
    - `random.randint(2)`: Use this for deciding ECB or CBC
    - `os.urandom(16)`: Generates 16 random bytes. Asks the operating system for the 16 bytes which is much more secure than using the random module.
    - `os.urandom(random.randint(5,10))`: Randomly chooses 5-10 bytes for appending and randomly chooses what those bytes will be

&nbsp;

### Challenge 12
**Goal:** Overall goal is to break ECB encryption by creating an oracle function and sending repeated calls to the oracle.
- The oracle will append the given string, pad it, and encrypt it. The key will be generated randomly but will be reused once it is generated.
- The attacker will be able to choose the start of the plaintext so it will be like this: `AES-128-ECB(your string || unknown-string, random-key)`
- The cost of this feels very high because you need to build a unique lookup for every single byte of the secret message but it still runs pretty quickly since its a computer. runtime for lookup building is `256 * n` where n is the number of bytes in the secret message. 
- Summarized steps for breaking ECB:
    1. Find block size: add 1 to the input length until ciphertext length jumps, then you will know the block size
    2. Confirm that it is ECB: Use challenge 11 detector to confirm its ECB
    3. Build a lookup: For all 256 byte values, encrypt 15 fillers + that byte to figure out what the first byte is.
    4. Recover the first byte: send block_size - 1 filler bytes so the output has the first byte of the secret.
    5. Repeat: use 14 fillers + the byte you know and so on to break the rest of the message.
    6. Stop when matching fails: this means you reached the padding
- You can condense the coding algorithm to a pretty small chunk of code but there is a lot of room for error in that chunk. Work on it piece by piece and keep building/changing the code to accomodate for longer messages. Start with just the first byte, then a full block, then the entire message.
- Useful Python tools:
    - `for i in range(256): bytes([i])`: generate the candidates of byte values
- Takeaways: this challenge is very dense and takes a lot of problem solving but it feels incredibly real in terms of breaking cryptography. We are using a legit AES encryption method and breaking it which is super cool!

&nbsp;

### Challenge 13
**Goal:** Create 4 different functions: a parser that turns `foo=bar&baz=qux&zap=zazzle` into a dict, profile_for(email) that returns encoded user profile and rejects & and =, an encrypt function that uses AES-128-ECB, a decrypt function that decrypts and parses. Final goal is to make a role=admin profile using ONLY the input to profile_for() to generate ciphertexts and the ciphertexts themselves.
- The admin role can be created by choosing an email such that `role=` ends on a block boundary. Then the last block can be replaced with admin (padded with PKCS#7)
- The attacker CANNOT access the decryption function, that is only for the server to check at the end
- The point is to show that ECB produces very clear block boundaries which can be abused.
- Useful Python tools:
    - `str.split()`: useful for parsing

&nbsp;

### Challenge 14
**Goal:** Repeat challenge 12 but this time there is a random count of random bytes prepended to the plaintext.
- The new formula is `AES-128-ECB(random-prefix || attacker-controlled || target-bytes, random-key)`
- Replicates real systems because usually there are cookies, headers, and tokens before the plaintext.
- If you can figure out the legnth of the prefix, then you can adjust the challenge 12 code to cut out the prefix blocks
- For this challenge, I chose to skip checking the number of blocks and if its ECB because we already did it before and we are certain of those traits.
- The idea for this is to have a filler of length 32 (2 blocks), then you keep adding a single byte to the filler until the original 32 bytes completely fills 2 blocks. This will show in the ciphertext with 2 identical, consecutive blocks. Then you can subtract the number of bytes added from the indice of the first identical block to get the length of the prefix.
- Doesn't need any new Python tools

&nbsp;

### Challenge 15
**Goal:** Write a function that checks if padding is valid PKCS#7. If it is, strip the padding
- Indicators of valid padding
    - All the padding bytes are equal
    - The number of padding bytes is equal to the value of each padding byte
- Useful Python tools:
    - `data[-1]`: gives the last byte as an int
    - `data[-n:]`: gives the last n bytes

&nbsp;

### Challenge 16
**Goal:** CBC encryption has dependencies between the blocks. So if one bit is flipped in the first block, that same bit will be flipped in the second block. We will abuse that by modifying the ciphertext to inject a statement into the decrypted plaintext.
- Write two functions. the first one will take an input and prepend/append the given strings while quoting out ; and = characters. Then it will pad the input and encrypt with a random key. The second function will decrypt and look for `;admin=true;`
- Some data like ; and = are important and treated like syntax. To "quote out" those symbols means to replace it with plain data that will not affect functionality of the syntax (I used percent encoding, ; -> %3B and = -> %3D)
- Flipping a bit in a block will result in that block being scrambled when decrypting. This means we need a sacrificial block.
- The prepended string fills blocks 0 and 1. Block 2 will be the sacrificial block, Block 3 will be the target block where ;admin=true; will be injected
- The attacker will send the data such that there are 16 filler bytes, "?admin?true?" then another 4 filler bytes. the "?" is a placeholder to replace in the ciphertext.
- In block 2, the bytes that correspond with the "?" placeholder in block 3 will be XOR-ed with "?" and the desired character (; or =). That means when the decrypter XORs block 2 and 3, the "?" character will cancel out and there will be left with only the desired character.
    - The attacker will alter the ciphertext with `ciphertext[i] ^= ord("?") ^ ord(desired char)` where i is the index in block 2 that mirrors the "?" in block 3
- Useful Python tools:
    - `bytearray(data)`: will turn the byte string into an array so you can use indexing
    - `ord(char)`: will get the integer value of a char and allow you to XOR it with an element of the byte array
- Takeaways: This challenge was extremely difficult to understand conceptually because the blocks are dependent on each other in CBC. Remembering how blocks affected each other was difficult. This challenge made it clear how being able to alter the ciphertext has drastic implications on security even if it doesn't involve deciphering a secret message.