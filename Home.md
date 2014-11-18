Welcome to the AIC-WS2014-G4-T1-Sentimental-Analysis wiki!

#### Vorgehensweise ####
A) Training:
- Definition des Training-Sets:
  * besteht aus positiv und negativ klassifizierten Tweets
  * anhand Twitter Search API mit :) bzw. :(
  * Anzahl t.b.d.
- Preprocessing (des Training-Sets)
- Tokenisierung (des Training-Sets)
- Training des Klassifiers anhand Training-Set:
  * Feature-Vektor = Wortliste (fix vordefiniert); Komponete des Vektors = Wort kommt im Tweet vor

B) Test (=> Tweets die eine Firma betreffen):
- Preprocessing (des Test-Sets)
- Tokenisierung (des Test-Sets)
- Klassifikation (auf Basis des Modells, das beim Training des Klassifiers entstanden ist)
  * Erstellung des Feature-Vectors für jeden Tweet
  * Klassifizierung jedes Tweets anhand Feature-Vektor
- Aggregierung der Werte
	 
----------------------------------

Preprocessor:
  - replace usernames
  - replace URLs
  - replace Hashtags
  - replace emoticons -- remove them, we should not consider them because we use noisy labels based on the emoticons
  - replace misspelled Words
  - remove stopwords (a, and, the, etc.)

Tokenizer:
  - Unigrams
  - Splitting anhand Whitespace / Punctation (Spezialfall von !!, ??)

-----------------------------------
