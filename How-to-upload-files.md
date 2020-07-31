## For techies

After deploying the solution, you can use ./tools/upload.py to upload files.

To upload multiple files, use this command in bash from the directory containing the files:

```
    find . -exec ../../tools/upload.py {} \;
```

## Using azcopy

You can use azcopy to upload files, too. You want the 'file-store' as the destination container. You can use subfolders to organize your files, too.

See azcopy --help for now, I'll revert with instructions later.

## Using Azure Storage Explorer

Download and install Azure Storage Explorer, and drag'n'drop files into the 'file-store' container. Hint: you can use subfolders to organize your files.