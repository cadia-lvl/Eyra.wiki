## Server:
Make an sql list of prompts in the chosen language. It would be best if these words cover as many of the sounds in the language as possible.
Add it to the Eyra software in Backend/db/ and in erase_and_rewind.sql
## Download and install Eyra on the phones and the server.
## Get consent from the users or their parents with the proper written/digital forms.

## User Installation of app:

## Data collection:
Label the phones with stickers (e.g. A1, A2, etc) until the devices themselves can be registered and properly tracked within Eyra (even by the field administrators)
During collection, administrators could act as evaluators to say if the audio is good or not.
### Consent: 
* Adults can consent in app if the Consent is set to true.
* Children will need a slightly different procedure
### Quality checking:
A week after the data collection has started (~500 hrs), run marosijo with kaldi. Then use the app with quality assurance, too.

During and after the collection, people evaluate the quality of the recordings using the Evaluate tab in the menu. 
There need to be different sets for test sets and training sets since they're evaluated differently. However, this all assumes that the data collection is for a machine learning ASR.

## Data sanitization & open sourcing:
Sanitize the data of any identifying personal details.
Open source the data on OpenSLR.org or malfong.is


