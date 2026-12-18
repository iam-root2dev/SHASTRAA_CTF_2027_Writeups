# Shaastra — Scan Mania

**Category:** OSINT / Forensics  
**Points:** 154  
**Flag:** `Shaastra{Th!s_1s_the_fl@g}`

## Challenge

> We found a disk while surfing through the internet. Analyze it.

The supplied archive contains a raw disk image. The goal is to inspect its filesystem and follow the clues hidden in the files and image metadata.

## 1. Extract and identify the disk

```bash
unzip diskkkk.zip
file diskkkk.img
fdisk -l diskkkk.img
```

The image contains a DOS/MBR partition table. Its Linux partition starts at sector `2048`, so the byte offset is `2048 × 512 = 1048576`.

Mount the partition read-only:

```bash
sudo mkdir -p /mnt/scan-mania
sudo mount -o loop,ro,offset=1048576 diskkkk.img /mnt/scan-mania
find /mnt/scan-mania -type f -print
```

The partition is ext4. Among the files are ordinary-looking documents and media, plus `Pictures/window.png` and a file named `Pictures/flag`.

## 2. Inspect the image files

Although `window.png` has a PNG extension, its file signature identifies it as HEIC. Image tools that detect formats by content can still open it. Inspect its EXIF metadata:

```bash
file /mnt/scan-mania/Pictures/window.png
exiftool /mnt/scan-mania/Pictures/window.png
```

The `CameraOwnerName` field contains a Base64 string:

```text
Vm14U1MySXlSa2RpUm14VllXdEtjVmxzVmxwTk1WcHlXa2MxYUZJd01UUlVNR2h2WVcxU05rMUVhejA9
```

It is Base64-encoded repeatedly. Decode the result four times:

```bash
value='Vm14U1MySXlSa2RpUm14VllXdEtjVmxzVmxwTk1WcHlXa2MxYUZJd01UUlVNR2h2WVcxU05rMUVhejA9'
for i in {1..4}; do
  value=$(printf '%s' "$value" | base64 -d)
  printf '%s\n' "$value"
done
```

The final decoded text is:

```text
Shaastra{Th!s_1s
```

This is the beginning of the flag, not the complete value.

## 3. Recover the rest from `flag`

The file named `Pictures/flag` is also HEIC despite having no image extension. Open or convert it, for example:

```bash
magick /mnt/scan-mania/Pictures/flag /tmp/flag.png
```

The image shows the handwritten continuation `_the_fl@g?`. The question mark is sentence punctuation; the flag continuation is `_the_fl@g`.

## Flag

```text
Shaastra{Th!s_1s_the_fl@g}
```
