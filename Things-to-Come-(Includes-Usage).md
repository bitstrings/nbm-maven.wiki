**Releases (Stable & Unstable): [Here](https://github.com/bitstrings/nbm-maven/wiki/Releases-%28Stable-&-Unstable%29)**

### Version 3.11.1-1

#### Goal `nbm:webstart-app`

 * Add `Application-Name` manifest attribute (security); **_DONE_**
 * Pack200.

**NOTE**

I am aware that signing an already signed jar requires a second JNLP. I am looking into this. So I recommend using `<signingRemoveExistingSignatures>true</signingRemoveExistingSignatures>` for the time being.


### Some Day

#### Goal `nbm:webstart-app`

 * Multiple signature handling;
 * Better performance.
