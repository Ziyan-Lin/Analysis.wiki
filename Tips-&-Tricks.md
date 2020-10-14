# Terminal Commands

## Permissions

- Set group write permissions for a directory

```bash
chmod -vR g+w some_dir/
```

- Set global read & execute permissions for a directory

```bash
chmod -vR a+rX some_dir/
```

- Set group for a directory

```bash
# chgrp new_group /path/to/file_or_dir
chgrp -Rv secshare some_dir
```

## Images

- Convert multipage PDF into single page PNG files with GhostScript [[source](http://superuser.com/questions/350201/convert-many-images-to-one-pdf-on-mac/854606?noredirect=1#comment1639104_854606)]

```bash
gs -o /path/to/output_page_%03d.png -sDEVICE=png16m -r150 /path/to/input.pdf
```

- Convert multiple single-page PDF files into one multi-page PDF file

```bash
FILES="$(find /path/to/dir/ -type f -name "*.pdf" | sort)"
gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=merged_output.pdf $FILES
```

- Convert multiple PNG files into single multi-page PDF with ImageMagick [[source](http://stackoverflow.com/questions/11002982/converting-multi-page-pdfs-to-several-jpgs-using-imagemagick-and-or-ghostscript?rq=1)]


```bash
convert "*.png" output.pdf
```

## Mac Commands

- Show hidden files in the Finder on Mac

```bash
defaults write com.apple.finder AppleShowAllFiles YES
killall Finder # Finder automatically restarts
```

- Restart a frozen Finder or Dock in Mac

```bash
killall -KILL Dock
killall -KILL Finder
```

## Servers & File Transfer

- Log into remote server, with X11 graphical windows enabled (requires XQuartz installed on your Mac)

```bash
ssh username@server.edu -Y 
```

- Log into remote server and immediately run a command

```bash
# find a file somewhere on the server
ssh username@server.edu find /path/to/server/source -maxdepth 1 -type f

# run a bunch of commands with a heredoc and pass in variables from your local session
my_var="foo"
ssh username@server.edu > server_info.txt << EOF
    echo "$my_var"
    sys_info="\$(uname -a)"
    echo "\$sys_info"
EOF
```

- Copy files from the remote server with `rsync`

```bash
rsync -avzheRn --progress --max-size=500K -e "ssh -p 501" username@server.edu:/path/to/server/source/ /path/to/local/destination/
```

- Copy directories from remote server with `scp`

```bash
scp -prP 501 username@server.edu:/path/to/server/source/\{dir1,dir2\} /path/to/local/destination/
```

## Misc

- Find files and execute commands on them

```bash
# using xargs
find ~/projects/ -type f -name "*.sh" -print0 | xargs -0 grep -l '\['

# using exec
find ~/projects/ -type f -name "*.sh" -exec grep -l '\[' {} \;

# using bash function
make_BED_from_GTF_gene_entries () {
local input_gtf="$1"
local output_bed="${input_gtf%%.gtf}.bed"
# convert GTF to BED using BEDOPS, after searching the GTF for only 'gene' entries
grep -E "[[:space:]]gene[[:space:]]" "$input_gtf" | convert2bed --input=gtf - | cut -f 1-3 | sort -k1,1N -k2,2n  > "$output_bed"
}

find /path/to/dir -name "*.gtf" | while read item; do 
    make_BED_from_GTF_gene_entries "$item"
done
```