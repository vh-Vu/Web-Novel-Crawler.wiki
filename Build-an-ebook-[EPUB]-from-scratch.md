# Introduction

**Target reader**

This wiki page is used to guide you - who wants to create your own custom ebook file from step by step

# Prerequisite

Does not required any additional tool, only an PC or even mobile device which supporting zip interacting.

You need to be a little bit familiar with html file.

# Guideline

## Before start

Please download our ebook [EPUB] skeleton at: xxxxxxxxxxxxxxxxxxxxxxxxx

After extract, you will get:

```shell
BOOK.zip  
    |-- META-INF  
            |-- container.xml  
    |-- cover.png  
    |-- cover_page.xhtml  
    |-- metadata.opf  
    |-- mimetype  
    |-- toc.ncx  
```


## Update book properties

You can update book properties by editing metadata.opf
In metadata.opf file, we provided the book properties as default like this: 
```html
            <metadata>
                <dc:title lang="vi">[Ten sach]</dc:title>
                <dc:creator>[Tac gia]</dc:creator>
                <dc:language>vi</dc:language>
                <dc:description>
                    <![CDATA[
                        <div>
                            <p>Dịch giả: dummy</p>
                            <p>Phát hành: daoquan.vn</p>
                            <p>Tổng số chương: 1854</p>
                        </div>
                    ]]>
                </dc:description>
                <dc:publisher>daoquan.vn</dc:publisher>
                <dc:contributor>dummy</dc:contributor>
                <dc:date>2024-12-26</dc:date>
                <dc:subject>Hài,Không hài,Mưa</dc:subject>
                <meta name="cover" content="cover"/>
            </metadata>
```

| Category | Tag name | Detail |
| -------- | -------- | ------- |
| Book name | dc:title | Replace dummy title [Ten sach] |
| Author | dc:creator| Replace dummy author [Tac gia] |
| Book Description | dc:description | [Optional] Add your book description <div> tag |
| Publisher | dc:publisher | [Optional] |
| Contributor | dc:contributor | [Optional] |
| Date | dc:date| [Optional] |
| Subject | dc:subject | [Optional] |

## Add book cover image

Simplest way to update book cover image is `replace the default cover.jpg to your cover.jpg file in BOOK.zip`

```shell
   List of cover image size fit your reader device
      - Kubo rakuten xx - 
      - Amazon Kindle paperwhite 3 - 600x800
      - Amazon Kindle paperwhite 5 - 
      - Amazon Kindle Oasis 1 - 
      - ....
```

You can also use the other image file format like: png, jpeg,.. but there additional step you need to do if you want to use choose other file name or format:

```shell
   remove cover.jpg
   copy your_image.png to BOOK.zip folderr
   update metadata.opf TBD
   update cover_page.xhtml TBD
```

## Add book chapter

### How to add a single chapter into an EPUB file

   - prepare chapter xhtml
   - update metadata
   - update toc

### How to add multiple chapters into an EPUB file

## Add Table of content

# Appendix

This is advanced to create the fantastic ebook

## Add fonts
TBD

## Add Annotation

* Highlighting

* Notes

* Bookmarks

* Links

* Embedded Media

* Footnotes and Endnotes

* Pop-up Annotations

## Add image in chapter

TBD

## Enhance Reding Experience
This chapter enable you personalize your ebook by providing several advanced setting:

### Margin setting
### Line Spacing
### Font Bold
### Paragraph alignment

Example:
   
```
Rose are red
Your eyes are blue
```

```
R ose  are  r ed
Violets are blue
```

### Auto line-break

   Example:

```
This is a paragraph with auto line
break
```

```
This is a paragraph with none line bre-
ak
```






