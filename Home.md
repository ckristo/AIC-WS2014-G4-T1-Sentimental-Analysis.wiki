## How to start the REST webservice ##

1. download and extract the following TAR file into the repo directory: [download](https://kindl.io/owncloud/public.php?service=files&t=d83e47f98c3b7ecca3b92f0f53354a1f) -- contains the folder structure and files needed by the classifier
2. run `mvn compile exec:java -Dexec.mainClass="at.ac.tuwien.infosys.dsg.aic.ws2014.g4.t1.webservice.rest.JettyTwitterSentimentRestService"` to start the webservice
3. use GUI (src/gui/index.html) to test the webservice

## Classifier training -- files ##

#### (Processed) training data (ARFF files) -- Sentiment140 ####

(see http://help.sentiment140.com/for-students/ for original data)

* 10k entries (5k+,5k-) [download](https://kindl.io/owncloud/public.php? service=files&t=99513d59c214bd98f275e8235c93ae01) (MD5: c1aed1c76841314250997141ca554d6a)
* 20k entries (10k+,10k-) [download](https://kindl.io/owncloud/public.php?service=files&t=c6570fc335668aa5e26d63d5ba667b95) (MD5: 347156a815170354da0e9da8aee2f544)
* 100k entries (50k+,50k-) [download](https://kindl.io/owncloud/public.php?service=files&t=d3f53d24b707537b700ea73714b901b8) (MD5: 313db80631934d4cb09bffa32031b8f1)
* 200k entries (100k+,100k-) [download](https://kindl.io/owncloud/public.php?service=files&t=4be0bdba616bd79b618b061581b81728) (MD5: 5b69335910ce5fdad597746d34612b29)
* 500k entries (250k+,250k-) [download](https://kindl.io/owncloud/public.php?service=files&t=ed98460adb82b7b884820fd7650ab2c0) (MD5: a5bd44a08fa06b2b27222892f23c9b89)

#### Trained classifier (WEKA) ####

(standard options used -- see WEKA API for classifier implementations mentioned below)

* 10k entries (5k+,5k-):
  - (attributes file): [download](https://kindl.io/owncloud/public.php?service=files&t=5a2cde8194dbeead8334b249ec38732c) (MD5: 4d03d6d701b623b2ca4251ae06ccf61c)
  - IBk: [download](https://kindl.io/owncloud/public.php?service=files&t=e91491f94ecf71943fd1853759899765) (MD5: c5bba5d081e15986549841ab4dab95a6)
  - NaiveBayes: [download](https://kindl.io/owncloud/public.php?service=files&t=2046c1c89573224dbcd426a5e7a358f9) (MD5: 66787c1e5010e22ca68c47062d027d78)
  - SMO: [download](https://kindl.io/owncloud/public.php?service=files&t=0d5b644c63653c949ef15d4bdb7975b8) (MD5: 693ce3917e0eb8385a500346f274daad)
  
* 20k entries (10k+,10k-)
  - (attributes file): [download](https://kindl.io/owncloud/public.php?service=files&t=917f0dec944c0f1110d08f9332a26dc3) (MD5: d93e97174dc684852e0c9aa9300a3f43)
  - IBk: [download](https://kindl.io/owncloud/public.php?service=files&t=7ea536883e067b589783d4be49a0ab98) (MD5: 07bf8a04b137dcf27aae5b42e5e49937)
  - NaiveBayes: [download](https://kindl.io/owncloud/public.php?service=files&t=8fbafd65833dfed4c1272910c110a3d4) (MD5: 44af3b90716d50fb91e57b3d706b640c)
  - SMO: [download](https://kindl.io/owncloud/public.php?service=files&t=0bcb1139e6248001cbe242c1ae63385e) (MD5: 2b8781b7f8f128b9b4362bbd9813428e)

* 100k entries (50k+,50k-)
  - (attributes file): [download](https://kindl.io/owncloud/public.php?service=files&t=1aa15ab15d3cda07e907137a19279dbe) (MD5: 4761367340aa06ca9267464dfa41202c)
  - IBk: [download](https://kindl.io/owncloud/public.php?service=files&t=02757f3cbae313d38471db6908a12e40) (MD5: 0d08c984cc0ecb22f7346174ee1757f4)
  - NaiveBayes: [download](https://kindl.io/owncloud/public.php?service=files&t=f69a63b275ed9894a59e8f743d944f46) (MD5: cc0fd9556b0fc85b6cef2741885e7588)
  - SMO: [download](https://kindl.io/owncloud/public.php?service=files&t=331dda1143721a5b8c2a92cb818ff3fb) (MD5: 38af148e5919cb2a45650612660ea040)

* 200k entries (100k+,100k-)
  - (attributes file): [download](https://kindl.io/owncloud/public.php?service=files&t=3ebcb97763983430d10ee3bb0478c42f) (MD5: 119e9759b7e24dc325f2e73042763250)
  - IBk: [download](https://kindl.io/owncloud/public.php?service=files&t=b23e09c8622bafacdcb1e80cec4f8789) (MD5: 926d3455942f0b40cb9b6275dd92a072)
  - NaiveBayes: [download](https://kindl.io/owncloud/public.php?service=files&t=ed48bcb7fdf52e02aa5a6e9af592aeb7) (MD5: e60e9b000fdae016162f1cf752623cbb)
  - SMO: [download](https://kindl.io/owncloud/public.php?service=files&t=83738b0096e78cd619ed21cac3d13047) (MD5: 3e08ef1ca8da376bd445a975f69d9709)

* 500k entries (250k+,250k-)
  - TODO (took too long / too much resources)

## Evaluation of classifier ##

* 10k  entries (5k+, 5k-)
  - IBk: correct: 207 instances (41.5663%); incorrect: 291 instances (58.4337%)
  - NaiveBayes: correct: 234 instances (46.988%); incorrect: 264 instances (53.012%)
  - SMO: correct: 262 instances (52.6104%); incorrect: 236 instances (47.3896%)

* 20k entries (10k+,10k-)
  - IBk: correct: 215 instances (43.1727%); incorrect: 283 instances (56.8273%)
  - NaiveBayes: correct: 232 instances (46.5863%); incorrect: 266 instances (53.4137%)
  - SMO: correct: 259 instances (52.008%); incorrect: 239 instances (47.992%)

* 100k entries (50k+,50k-)
  - IBk: correct: 238 instances (47.7912%); incorrect: 260 instances (52.2088%)
  - NaiveBayes: correct: 240 instances (48.1928%); incorrect: 258 instances (51.8072%)
  - SMO: correct: 272 instances (54.6185%); incorrect: 226 instances (45.3815%)

* 200k entries (100k+,100k-)
  - IBk: correct: 242 instances (48.5944%); incorrect: 256 instances (51.4056%)
  - NaiveBayes: correct: 244 instances (48.996%); incorrect: 254 instances (51.004%)
  - SMO: correct: 262 instances (52.6104%); incorrect: 236 instances (47.3896%)
