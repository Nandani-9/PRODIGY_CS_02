<img src="./assets/banner.svg" width="100%" alt="PRODIGY_CS_02: Image Encryption"/>

<p align="center">
  <img src="https://img.shields.io/badge/Python-a78bfa?style=flat-square&logo=python&logoColor=white&labelColor=0d0a16" alt="Python"/>
  <img src="https://img.shields.io/badge/Pillow-f472b6?style=flat-square&labelColor=0d0a16" alt="Pillow"/>
  <img src="https://img.shields.io/badge/XOR-a78bfa?style=flat-square&labelColor=0d0a16" alt="XOR"/>
</p>

Encrypts and decrypts images by changing their pixels. Every red, green and blue value is XOR-ed with a secret key from 1 to 255.

| Original | Encrypted | Decrypted |
|:---:|:---:|:---:|
| <img src="./samples/original.jpg" width="260"/> | <img src="./samples/encrypted.png" width="260"/> | <img src="./samples/decrypted.jpg" width="260"/> |

## How it works

XOR undoes itself: `(value ^ key) ^ key == value`. So the same function encrypts and decrypts, as long as the same key is used. The alpha (transparency) channel of RGBA images is left untouched, so the file stays a valid image.

## Run it

```bash
pip install -r requirements.txt
python image_encryption.py
```

The program asks whether to encrypt or decrypt, then for the input image, the output path and the key.

> **Save encrypted images as `.png`.** PNG is lossless. JPEG compression changes pixel values slightly, and after that the XOR can't recover the original.

## Limits

A single-byte XOR only changes the colours, so the picture is still easy to recognise, as the encrypted sample shows. It's a lesson in pixel manipulation, not real protection. A proper cipher such as AES would hide the image completely.

---

<sub>Part of the Prodigy InfoTech Cybersecurity Internship · [01 Caesar Cipher](https://github.com/nandani-9/PRODIGY_CS_01) · **02 Image Encryption** · [03 Password Checker](https://github.com/nandani-9/PRODIGY_CS_03) · [04 Keylogger](https://github.com/nandani-9/PRODIGY_CS_04) · [05 Packet Sniffer](https://github.com/nandani-9/PRODIGY_CS_05)</sub>
