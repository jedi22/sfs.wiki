# sFS - A Steganographic Filesystem
sFS is an idea I had during some free time at university about if it would be possible to create an entire filesystem within the steganographic space of other files. I knew tools like JSteg existed but it could only hide one file inside one Jpeg, I think.

For steganography, in order to keep the file looking normal, you often do not have a lot of space to work with, so to create a filesystem it would need to work with many files and create contiguous space out of it. This is what sFS does.

## Pluses
- Add an extra level of protection to files, hide and encrypt
- Easy to use in other projects due to the structure and licence
- Can easily support any file type you can write a handler for

## Caveats
- Currently if you delete a file, the space is not returned to the system until the disk is remounted
- You can't create folders
- It's slower than using a tradition encrypted disk