# Style conventions
A longish text can be found in emc2/src/CodingStyle - see [http://git.linuxcnc.org/gitweb?p=emc2.git;a=blob;f=src/CodingStyle;h=cefda34b2d9386697115781c4fdb526580446f2a;hb=02d9bfa0d7ff1e3feb586bf0c83ab64b5f0b3f3c](http://git.linuxcnc.org/gitweb?p=emc2.git;a=blob;f=src/CodingStyle;h=cefda34b2d9386697115781c4fdb526580446f2a;hb=02d9bfa0d7ff1e3feb586bf0c83ab64b5f0b3f3c)

## Editing with Emacs

I found the following settings in .emacs gives acceptable results (default indentation of 2 characters is unusable):

    (setq c-default-style
       '((other . "gnu")))
    (setq c-basic-offset 4)

## Eclipse

To match the emc source style:
goto c++,code style

define your own code style based on GNU

General settings: Tab policy = mixed, indentation size = 4, Tab size = 8



## Others

Please add.
