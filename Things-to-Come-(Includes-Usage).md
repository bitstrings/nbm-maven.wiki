**Releases (Stable & Unstable): [Here](https://github.com/bitstrings/nbm-maven/wiki/Releases-%28Stable-&-Unstable%29)**

### Version 3.11.1-2

#### Goal `nbm:webstart-app`

 * Multiple signatures handling;
 * New `verifyJnlp` parameter: JNLP verification;
 * New `validateJnlpDtd` parameter: turns off online JNLP schema validation.


**NOTE**

I am aware that signing an already signed jar requires a second JNLP. I am looking into this. So I recommend using `<signingRemoveExistingSignatures>true</signingRemoveExistingSignatures>` for the time being.


### Some Day

#### Goal `nbm:webstart-app`

 * Better performance.
