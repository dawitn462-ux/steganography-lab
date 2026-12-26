# Digital Steganography with Kali Linux

A lab exercise that hides a secret message inside a JPEG image and recovers it, using **Steghide** (command line) and **StegoSuite** (graphical).

Steganography hides that a message exists. Cryptography, by contrast, makes a message unreadable.

## Objectives

- Understand the basics of digital steganography
- Hide a text message in a JPEG image with Steghide
- Extract it with a passphrase and check that it matches the original
- Explore StegoSuite

## Tools

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system for the lab |
| Terminal and Nano | Run commands and write the message |
| Steghide | Hide and extract data from the command line |
| StegoSuite | Hide and extract data through a GUI |
| `Cat.jpg` | Cover image |

## Part 1: Steghide

### 1. Install Steghide
```bash
sudo apt-get install steghide -y
```
![Installing Steghide](screenshots/01-install-steghide.jpg)

### 2. Create the secret message
```bash
touch secrettext.txt
nano secrettext.txt      # type: Anti-forensic technique
cat secrettext.txt
```
The screenshot also shows the start of the `wget` download of the cover image.

![Creating the secret message](screenshots/02-create-secret.jpg)

### 3. Check the cover image
```bash
ls
```
![Cat.jpg and secrettext.txt](screenshots/03-check-cover-image.jpg)

### 4. Embed the message
```bash
steghide embed -cf Cat.jpg -ef secrettext.txt
```
Enter a passphrase twice. The output ends with `done`.

![Embedding with Steghide](screenshots/04-steghide-embed.jpg)

### 5. Extract and verify
```bash
steghide extract -sf Cat.jpg -xf recovered.txt
cat recovered.txt
```
The original message is displayed.

![Extracting with Steghide](screenshots/05-steghide-extract.jpg)

## Part 2: StegoSuite

### 6. Install StegoSuite
```bash
sudo apt-get install stegosuite -y
```
![Installing StegoSuite](screenshots/06-install-stegosuite.jpg)

### 7. Open the application
```bash
stegosuite gui
```
![StegoSuite window](screenshots/07-stegosuite-gui.jpg)

### 8. Embed a message
Load the cat image, type the message and click **Embed**. The result is saved as `Cat_embed.jpg`.

![Embedding completed](screenshots/08-stegosuite-embed.jpg)

### 9. Extract the message
Enter the password and click **Extract**. StegoSuite reports "Extracting completed". The password is hidden in this screenshot.

![Extracting completed](screenshots/09-stegosuite-extract.jpg)

## Results

- Steghide hid the text in `Cat.jpg` and recovered it with matching wording.
- StegoSuite embedded a message, saved `Cat_embed.jpg` and reported a completed extraction.

## Conclusion

Both tools showed that text can be hidden in an ordinary image and recovered later. Investigators should know these methods, because an ordinary-looking image can carry hidden evidence.

## Disclaimer

For educational use only.
