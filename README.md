# Steganography Project

This project demonstrates **image-based steganography** using `steghide` and `ImageMagick` on a Linux (Kali) system. The goal is to hide one image inside another securely.

---

## What is Steganography?

Steganography is the practice of **hiding data inside other data**. Any file type—text, image, video, or audio—can be used. It helps avoid detection:

- If someone doesn’t know data exists, they are unlikely to attempt to hack it.
- Useful for journalists, activists, corporations, or even malicious actors.
- Helps pass sensitive information past censors, hide secrets from attackers, or obscure evidence from law enforcement.

---

## How Digital Image Steganography Works

- Digital images are made of **pixels**, each representing a **color value** (Red, Green, Blue).  
- Each color value uses **8 bits**.
- The **least significant bits (LSBs)** of a cover image can be replaced with the **most significant bits (MSBs)** of a secret image.  
- This technique hides the secret image inside the cover image with minimal visual distortion.

---

## Tools Used

- **Steghide**: Used to embed and extract hidden files from images.
- **ImageMagick**: Used to manipulate image sizes (necessary for embedding large files).

### Installing Tools

```bash
sudo apt install steghide imagemagick
Project Files
Safe.jpg — The original cover image

Secret.jpg — The image to hide

Huge Safe.jpg — Enlarged version of the cover image for embedding

Hidden.jpg — Stego image containing the hidden file

Reveal.jpg — Extracted secret image

Steps Performed
1. Prepare Files
Navigate to your project directory:

bash
Copy code
cd ~/Desktop/SteganographyProject
ls
# Safe.jpg  Secret.jpg
2. Resize Cover Image (if necessary)
If the cover image is too small to hide the secret image:

bash
Copy code
convert "Safe.jpg" -scale 7200x "Huge Safe.jpg"
3. Embed Secret Image
bash
Copy code
steghide embed -cf "Huge Safe.jpg" -ef "Secret.jpg" -sf "Hidden.jpg"
You will be prompted to enter a passphrase twice.

Output:

bash
Copy code
embedding "Secret.jpg" in "Huge Safe.jpg"... done
writing stego file "Hidden.jpg"... done
4. Verify Embedded Data
bash
Copy code
steghide info "Hidden.jpg"
Enter the passphrase to reveal:

pgsql
Copy code
embedded file "Secret.jpg":
    size: 92.1 KB
    encrypted: rijndael-128, cbc
    compressed: yes
5. Extract Secret Image
bash
Copy code
steghide extract -sf "Hidden.jpg" -xf "Reveal.jpg"
Enter the passphrase.

Output:

kotlin
Copy code
wrote extracted data to "Reveal.jpg"
Notes
Passphrase consistency is crucial. Make sure to type the same passphrase when embedding and extracting.

Ensure the cover image is large enough to hold the secret data.

Using ImageMagick to resize images can help if embedding fails due to file size limitations.

References
Steghide Documentation

ImageMagick Official Documentation
