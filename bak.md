Bak is a useful utility for creating file backups of other files. Feed files in, get copies of the files, with the suffix `.bak`, out.

#### Use:

```
   bak {original_file1} {original_file2...}
```

#### Example:

```
   [foo@bar ~]$ ls
   background.jpg   importantstuff.txt   oldfiles.zip
   [foo@bar ~]$ bak importantstuff.txt
   [foo@bar ~]$ ls
   background.jpg   importantstuff.txt   importantstuff.txt.bak   oldfiles.zip
   [foo@bar ~]$ bak background.jpg oldfiles.zip
   [foo@bar ~]$ ls
   background.jpg   background.jpg.bak   importantstuff.txt   importantstuff.txt.bak
   oldfiles.zip   oldfiles.zip.bak
```

#### Arguments:

```
   Bak takes no arguments, although the future looks bright!
```