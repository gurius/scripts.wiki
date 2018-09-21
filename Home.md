### Welcome to the scripts wiki!

Just run install_scripts from "." folder.

***

`#scripts/$ . install_scripts.sh`


"install_mscripts.sh" is a script which copy 4 scripts to a directory "~/scripts" and write an aliases in "~/.bashrc".

`1. mvt           ---- "macvtire.sh"`
`2. mvd           :::: "macvdvoetochie.sh"`
`3. mv2t           . . "v2tochki.sh"`
`4. fmac           - : "iz2tochkivtivd.sh"`


"iz2tochkivtivd.sh" - convert mac-address from "0mac.mac0.0mac" format to "0m:ac:ma:c0:0m:ac" or "0m-ac-ma-c0-0m-ac" format.

#$fmac 0mac.mac0.0mac :

output of "fmac" command will be look like this:

#$      --->	0m:ac:ma:c0:0m:ac    <---

if second parameter will be "-"
***


#$fmac 0mac.mac0.0mac -

then output will look like this:

#$      --->	0m-ac-ma-c0-0m-ac    <---


* "macvdvoetochie.sh"    convert from "0m-ac-ma-c0-0m-ac" to "0m:ac:ma:c0:0m:ac".
* "macvtire.sh"          convert from "0m:ac:ma:c0:0m:ac" to "0m-ac-ma-c0-0m-ac".
* "v2tochki.sh"          convert from "0m:ac:ma:c0:0m:ac" or "0m-ac-ma-c0-0m-ac" to "0mac.mac0.0mac".

For me it is an easiest way to solve a problem with different mac-address formats.
Bonus: killskype.sh - I think you know what does that script.
***

***
