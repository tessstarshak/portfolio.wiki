
**Chertsey Tiles: Predicting Words From Tile Fragments**

**Introduction**

The mid 13th century Chertsey tiles are remnants of a tile floor from the Chertsey Abbey in Surrey, England. The tiles, accompanied with images, recounted stories from the Crusades, specifically King Richard I the Lionhearted leading the Third Crusade against Saladin. When King Henry VIII ordered the dissolution of the monasteries, however, the floor was destroyed, and the tile fragments dumped into a pile. Since their rediscovery in the 1850s, scholars have tried to pieced back together the tiles and understand what the text, and story, read. At Holy Cross, Dr. Amanda Luyster, a professor in the Art History department, is leading the effort to recreate the text and piece the tiles back together. When speaking about her work it became clear, however, that she was having a hard time predicting what word a certain fragment could be part of. Professor Luyster would look through a dictionary and select a word she thought made the most sense. There were many problems in this process though, as she was not using a dictionary specific to Medieval Latin words, it took a lot of time, she was unable to find every possible word the fragment could be and was introducing a lot of biases into selecting words. Using advances in digital reading, I hoped to remove some of the biases in word selection by presenting a list of possible words the fragment could be part of, using a word bank drawn from texts written at a similar time as the tiles were created and containing a similar set of vocabulary. 

**Method**

The Chertsey tiles were not created following any specific texts, to current scholarly knowledge, so I had to find digitized texts which would share some vocabulary with the tiles. I was able to identify two corpus of texts that were available online, the first was Richard of Devizes' _Chronicles of Richard I_, written in 1192. The text, from archive.org, had very messy OCR and required a lot of editing to get a majority of the words into a good format. A sample from the second page of the corpus is below, the entire unedited text is saved as file UneditedChroniclesofRichardI.txt. 

> uno pede quo voluerit frater, altero remanente in 
> cella. Magnum et profundum sacramentum de- 
> bere ostium habere quod pateat, per quod intrare 
> vel exire non liceat. Miror et aliud; omnibus 
> bonis temporalibus abundantes, tanquam nihil 5 
> habentes et omnia possidentes, omnibus miseri- 
> cordiores hominibus et humaniores, plenissimam 
> ad vos invicem caritatem habentes, caritatis af- 
> fectum dimidiatis ad advenas, benedicite sine prae- 
> benda dantes hospitibus. Miror et tertium ; viri lo 
> viventes vobis extra seculum secreto ac singu- 
> lariter, omnes res gestas in seculo scitis ut fiunt, 
> et quandoque praescitis antequam fiant. Nec id 
> ad injuriam taciturnitatis vestrae, plusquam Pytha- 
> goricae, me dixisse credideris, cum tantse gravitatis is 
> viros, tam arduae professionis, preesumere audeam 
> prophetare potius deliramenta mundi quam fabu- 
> lari. 

> § 2. Verumtamen etsi omnia sciens Deus vo- 
> biscum sit, ut putatur, et in vobis et in IIIo sciatis 20 
> omnia, non ab homine neque per hominem, vo- 
> luisti, ut aiebas, ut exercitium meum tibi fieret 
> solatio, quatcBus meta novae morphoseos, quam 
> mundus movit mutans quadrata rotundis, maxime 
> post transmigrationem vestram ad coelum cel- 25 
> latum, tibi Chronica scriberem, ut mundus tibi, 
> amplius prae oculis habita ejus mobilitate, vile- 
> sceret, et amati memoriam nota tibi litera reprae- 
> sentaret. O me felicem ! si sancta illa anima, si 
> angelus Domini, si deificatus homo et jam de so 
> numero deorum factus, coram magno Deo mei vix 
> hominis meminisse dignetur. Feci quod petieras. 

I needed to remove the line numbers, page headings and reconnect words separated by dashes in a line break. The following two codes were used, the first one line to remove line numbers and the second, scripttoremovedashes.scala, to reconnected separated words. This resulted in the file, EditedWithoutDashes.txt.    

      sed -e 's/[0-9]//g' <UneditedChroniclesofRichardI.txt >EditedWithoutHeadingsandNumbers.txt

      import scala.io.Source
      object WithoutDashes {
        def main(args: Array[String]) {
           val uneditedtxt = Source.fromFile(args(0)).getLines.toVector
           val withoutdashes = uneditedtxt.map( l => l.replaceFirst("- $", "") ).mkString
           println (withoutdashes)
           }
          }
      WithoutDashes.main(args)

The resulting text, EditedWithoutDashes.txt, a sample is below, still contained OCR errors however, a majority of the words of the text were acceptable and as the words, not the entire text were what interested me, I continued. 

> uno pede quo voluerit frater, altero remanente in cella. Magnum et profundum sacramentum debere ostium habere quod pateat, per quod intrare vel exire non liceat. Miror et aliud; omnibus bonis temporalibus abundantes, tanquam nihil  habentes et omnia possidentes, omnibus misericordiores hominibus et humaniores, plenissimam ad vos invicem caritatem habentes, caritatis affectum dimidiatis ad advenas, benedicite sine praebenda dantes hospitibus. Miror et tertium ; viri lo viventes vobis extra seculum secreto ac singulariter, omnes res gestas in seculo scitis ut fiunt, et quandoque praescitis antequam fiant. Nec id ad injuriam taciturnitatis vestrae, plusquam Pythagoricae, me dixisse credideris, cum tantse gravitatis is viros, tam arduae professionis, preesumere audeam prophetare potius deliramenta mundi quam fabulari. § . Verumtamen etsi omnia sciens Deus vobiscum sit, ut putatur, et in vobis et in IIIo sciatis  omnia, non ab homine neque per hominem, voluisti, ut aiebas, ut exercitium meum tibi fieret solatio, quatcBus meta novae morphoseos, quam mundus

The other text I used, William of Tyre's _A History of Deeds Done Beyond the Sea_, written between 1170 and 1184, focused on the First Crusade and had a much cleaner OCR from latinlibrary.org. In using a second text, I attempted to remove some of the biases that would occur if I only used one text's vocabulary and increased the number of words in my vocabulary list. I used the first five books of the entire text and saved it as WilliamofTyreUneditedTxt.txt, a sample of which is below.  

> Dei patientia sanctae Tyrensis Ecclesiae minister indignus, venerabilibus in Christo fratribus, ad quos praesens opus pervenerit, aeternam in Domino salutem.
> Periculosum esse et grandi plenum alea regum gesta describere, virorum prudentium nemo est qui dubitet. Nam, ut laborem, juge studium, perennes vigilias, quibus hujusmodi solent indigere negotia, penitus omittamus, duplex historiographis certum est imminere praecipitium: quorum vix est, ut alterutrum declinare valeant. Effugientes enim Charybdim, Scyllam incurrunt, quae succincta canibus, non minus novit procurare naufragia. Aut enim rerum gestarum veritatem prosequentes, multorum in se conflabunt invidiam; aut indignationis gratia leniendae, rerum occultabunt seriem in quo certum est non deesse delictum. Nam rerum veritatem studiose praeterire, et occultare de industria, contra eorum officium esse dignoscitur. Ab officio autem cadere, procul omni dubio, culpa est; si tamen vere dicitur officium, congruus actus uniuscujusque personae, secundum mores et instituta patriae. Rerum autem incontaminatam prosequi gestarum seriem, et veritatis regulam non deserere, res est quae indignationem solet saepius excitare, juxta illud quod vetere proverbio dici solet: Obsequium amicos, veritas odium parit. 

Once I had two texts, I split the texts, using the script wordlistscript.scala, into individual words to compile a word list and put each word into the lower case to remove any possibility of case influencing the results. 

    import scala.io.Source
      val text = Source.fromFile("EditedWithoutDashes.txt").getLines.mkString.split("\\W").filterNot(_.isEmpty)
      val smallwords = text.map(_.toLowerCase)
      val words = smallwords.toVector.mkString(",")
      println(words)
      val textTwo = Source.fromFile("WilliamofTyreUneditedTxt.txt").getLines.mkString.split("\\W").filterNot(_.isEmpty)
      val moreSmallWords = textTwo.map(_.toLowerCase)
      val wordsTwo = moreSmallWords.toVector.mkString(",")
      println(wordsTwo)

An excerpt from the resulting list, saved as EntireWordList.txt, is below. 
> venerabili,patri,et,semper,domino,roberto,olim,priori,wintoniensis,ecclesiae,suus,ricardus,dictus,divisiensis,si,bonum,est,quod,inchoavit,in,eo,perseverare,postquam,bono,omine,de,nostra,wintoniensi,ecclesia,cartusiam,profectus,es,multum,et,saepe,desideravi,subsequi,sic,profectum,tecum,forte,remansurus,certo,autem,visurus,quid,ageres,qualiter,viveres,quanto,cella,cartusiae,celsior,sit,et,coelo,vicinior,claustro,wintoniae,voluit,deus,tandem,voto,meo,satisfacere,veni,et,utinam,solus,venissem,fui,ibi,me,tertio,fueruntque,qui,mecum,venerant,mihi,causa,recessus,meum,illis,velle,displicuit,fervoremque,non,dicam,errorem,frigere,mihi,feceruht,vidi,apud,vos,quod,alibi,non,videram,quod,non,credideram,quod,minus,mirari,poteram,quam,deceret,in,qualibet,cellarum,vestrarum,est,unum,ostium,ex,instituto,quod,vobis,aperire,licet,ad,placitum,sed,per,illud,exire,non,licet,nisi,tantum,ita,ut,unus,pedum,citra,limen,in,cella,semper,remaneat,egrediatur,uno,pede,quo,voluerit,frater,altero,remanente,in,cella,magnum,et,profundum,sacramentum,debere,ostium,habere,quod,pateat,per,quod,intrare,vel,exire,non,liceat,miror,et,aliud,omnibus,bonis,temporalibus,abundantes,tanquam,nihil,habentes,et,omnia,possidentes,omnibus,misericordiores,hominibus,et,humaniores,plenissimam,ad,vos,invicem,caritatem,habentes,caritatis,affectum,dimidiatis,ad,advenas,benedicite,sine,praebenda,dantes,hospitibus,miror,et,tertium,viri,lo,viventes,vobis,extra,seculum,secreto,ac,singulariter,omnes,res,gestas,in,seculo,scitis,ut,fiunt,et,quandoque,praescitis,antequam,fiant,nec,id,ad,injuriam,taciturnitatis,vestrae,plusquam,pythagoricae,me,dixisse,credideris,cum,tantse,gravitatis,is,viros,tam,arduae,professionis,preesumere,audeam,prophetare,potius,deliramenta,mundi,quam,fabulari,verumtamen,etsi,omnia,sciens,deus,vobiscum,sit,ut,putatur,et,in,vobis,et,in,iiio,sciatis,omnia,non,ab,homine,neque,per,hominem,voluisti,ut,aiebas,ut,exercitium,meum

To prepare the tiles to be in usable format I had to decipher the abbreviations found on many of the tiles. I used a variety of sources to understand the abbreviations, _Examples of English Handwriting 1150-1750_ by Hilda E.P. Grieve, a document on Westminster tiles, file:///C:/Users/Therese/AppData/Local/Temp/Westminster%20Abbey%20Chapter%20House%20Scan.pdf,  an article on using OCR to read abbreviations, http://rhythmvs.herokuapp.com/articles/AnthroponymicalLexicon, and a very helpful Wikipedia page on scribal abbreviations, https://en.wikipedia.org/wiki/Scribal_abbreviation. I was able to figure out some of the symbols and expand the words; though not all the symbols used in the tiles. I also, when compiling a list of the tiles, marked whether it was clear if the tile fragment came at the end or beginning of a word. Once I had a good number of text from the tiles I proceeded with writing a script to find words that contained that fragment of words. 

I took advantage of the sliding function on scala that split every word into a certain number ngram, writing script ngramscript.scala, see below. I used the word list I complied as the text to be split into ngrams. I added a ^ to delineate the beginning of a word and # to delineate the end of a word. In this way I could search for groups of letters that specifically began or came at the end of a word. I also looked to see what letters followed the fragment I provided and the frequency of their occurrence together. This provided a way to see what combination of the letters occurred most in the word list, and would provide some backing to selecting one word over another in the future.

    import scala.collection.mutable.ListBuffer
    import scala.io.Source
     def ngram(n: Int, s: String) = {
      val letters = s.toList
      val threeslideList = letters.sliding(n).toList
      threeslideList.map(_.mkString(""))
       }
    def nextNgram(s: String, wordlist: Array[String]) = {
     val n = s.size
     val longwords = wordlist.filter(_.size > n)
     val ngramList = longwords.map(w => ngram(n,w))
     val matchingLists =  ngramList.filter(_.contains(s))
     val fullword = matchingLists.map(_.sliding(n)).toVector.mkString("")
     var nextN = new ListBuffer[String]()
     for (mtch <- matchingLists) {
       val idx = mtch.indexOf(s)
       val nextIndex = idx + 1
       if (nextIndex < mtch.size) {
        nextN += mtch(nextIndex)
       } else {
       //
       }
      }
      nextN
    }
    // s is string to search for
    object ngram {
    def main(args: Array[String]) = {
      val s = args(0)
      val lns = Source.fromFile("EntireWordList.txt").getLines.toVector.mkString
      val words = lns.split("\\W").filterNot(_.isEmpty).map(w => "^" + w + "#")
      val fullwords = words.filter(_.contains(s)).toVector.mkString(",")
      println("Fullword possibilities: " + fullwords)
      val fullwordssz = fullwords.size
      println("Number of full words containing s: " + fullwordssz)
      val results = nextNgram(s,words)
      println("Testing ngram searching!")
      println("Searching for n-gram: " + s)
      println("Number possible next ngrams: " + results.size)
      val grouped = results.groupBy(w => w)
      val counts = grouped.map { case (k,v) => (k,v.size) }
      for (cnt <- counts) {
        println(cnt)
      }
      }
     }
     ngram.main(args)


**Results**

The results from running the script with the word fragments have been intriguing thus far. The analysis has worked better for some words compared to others. The fragments I have run using the code are in my repository, I will focus on four fragments here to demonstrate the variety of results. The first is a tile that contains the fragment rica, with punctuation indicating it is at the beginning of a word. I ran the script with ^rica as the string and received the results below, saved as resultsfor^rica.txt.       

> Fullword possibilities: ^ricardus#,^ricardus#,^ricardum#,^ricardi#,^ricardus#,^ricardus#,^ricardi#,^ricardus#,^ricardo#,^ricardi#,^ricardus#,^ricardus#,^ricardi#,^ricardum#,^ricardi#,^ricardo#,^ricardo#,^ricardus#,^ricardum#,^ricardus#,^ricardo#,^ricardus#,^ricardus#,^ricardus#,^ricardus#,^ricardo#,^ricardo#,^ricardus#,^ricardi#,^ricardus#,^ricardus#,^ricardus#
>
> Number of full words containing s: 339

> Testing ngram searching!

> Searching for n-gram: ^rica

> Number possible next ngrams: 32

> (ricar,32)

There was already a strong inclination that the fragment was the word ricardus, the Latin form of Richard, however there was no substantial evidence that it was not also a fragment from another word. For the word list I provided, so in the two texts I used to create the word list, all of the full words beginning with the letters rica were some form of ricardus. The next ngrams all have the letter r, meaning all the next possible letters are part of ricar. This was a unexpected but very compelling result. 

When it this was repeated for fragment rex, the results were again helpful. The obvious guess would be that rex was not a fragment rather one word, rex, as the tiles are about King Richard I. This was supported by the results, below, for the words of the word list rex occurred most frequently as an entire word. 

> Fullword possibilities: ^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^summumquesilentiumyrex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^perrexit#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rexanglomm#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^erexerant#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^direxit#,^rex#,^rex#,^rex#,^rex#,^rex#,^insurrexit#,^rex#,^rex#,^rex#,^erexerant#,^direxerunt#,^rex#,^rex#,^rex#,^rex#,^rex#,^rex#,^porrexerat#,^rex#,^direxerat#,^direxit#,^rex#,^direxerat#,^direxerat#,^direxit#,^direxisse#,^direxit#,^direxit#,^direxerunt#
>
> Number of full words containing s: 876

> Testing ngram searching!

> Searching for n-gram: rex

> Number possible next ngrams: 127

> (exe,8)

> (exa,1)

> (exi,8)

> (ex#,110)
 
For rex, in this word list, the highest frequency of the next ngram was ex#, meaning at the end of a word, thus referencing the word rex. The other words that contain rex are direxerit, insurrexit, erexerant and perrexit. The results support the theory that the fragment rex is not a fragment, but the other words that contain rex should be considered and cannot be ruled out. This fragment search also shows a place where the script could be improved as two additional letters after the fragment are required to determine which of the next possible words are more likely to be used in the tiles compared to the others. The other four words that contain rex all follow the letters with e or i, making it hard to decide which word is the next most common word containing rex. 

The results for fragment gli were not expected but very obvious. The words that could contain this grouping of letters were mainly forms of anglia, or the Latin form of England. It is obvious that texts, and potentially the tiles, discussing the Crusades from England's perspective would contain a large number of references to the country, yet it had never been considered by Professor Luyster. The next highest frequency of use was negligo. The results are shown below. 

> Fullword possibilities: ^anglia#,^angliae#,^angliae#,^anglicum#,^angliae#,^angliam#,^angliam#,^angliae#,^anglidb#,^angliae#,^angliae#,^angliae#,^angliae#,^anglia#,^anglis#,^anglise#,^anglis#,^angliae#,^angliae#,^angliae#,^angliae#,^anglias#,^angliae#,^angliam#,^anglise#,^anglia#,^angliae#,^angliam#,^angliae#,^angliam#,^angliam#,^angliae#,^gliam#,^angliam#,^anglise#,^angliam#,^angliam#,^angliam#,^anglia#,^anglica#,^anglica#,^anglis#,^angli#,^anglia#,^angliam#,^anglia#,^angliam#,^angliam#,^augliam#,^anglis#,^angligenas#,^angligenas#,^angliae#,^angliae#,^angliae#,^angli#,^negligenda#,^negligentes#,^anglia#,^negligere#,^negligens#,^negligere#,^negligentius#,^negligentius#,^negligentes#,^negligere#

> Number of full words containing s: 678

> Testing ngram searching!

> Searching for n-gram: gli

> Number possible next ngrams: 66

> (lid,1)

> (li#,2)

> (lic,3)

> (lis,7)

> (lig,11)

> (lia,42)

The last example fragment, oria, shows the limitations of the ngram script and where it needs to be altered and updated. The fragment comes at the end of a word, and the results found a variety of words that oria could be the end of. The results do not, however, count the number next possible n-grams as the fragment is at the end of words, and the code is written to only count the letters that come after the entered text not before. Therefore the results, while interesting, are not exceptionally helpful as they do not show the different occurrences of words containing oria# numbers of possible following letters. 

> Fullword possibilities: ^gloria#,^victoria#,^victoria#,^memoria#,^tictoria#,^diversoria#,^gloria#,^tyrehistoria#,^historia#,^gloria#,^victoria#,^victoria#,^victoria#,^memoria#,^memoria#,^tentoria#,^consolatoria#,^victoria#,^victoria#,^tentoria#,^memoria#,^victoria#,^historia#,^gloria#,^gloria#,^gloria#,^gloria#,^victoria#,^tentoria#,^tentoria#,^gloria#,^tentoria#,^tentoria#,^tentoria#,^victoria#,^victoria#,^victoria#,^victoria#,^memoria#,^victoria#,^victoria#,^victoria#,^mutatoria#,^gloria#,^victoria#,^historia#,^victoria#,^memoria#,^victoria#,^victoria#,^memoria#,^memoria#,^victoria#,^memoria#,^victoria#,^tentoria#,^diversoria#,^victoria#

> Number of full words containing s: 623

> Testing ngram searching!

> Searching for n-gram: oria#

> Number possible next ngrams: 0  

**Discussion** 

The results, so far, have been interesting, and more relevant than I was expecting. There does appear to be overlap in vocabulary used in the tiles and in the texts I found. For some of the tiles, the vocabulary returned certainly contain more words than one person could possibly find, or, for other tiles, the vocabulary being found is exactly the word expected, such as in rica and ricardus. The word frequency of words containing the fragment allows increased confidence in selecting a certain word over another. The script could be improved, however, to achieve even better results. Additional next grams, not just one letter, rather two to three, would provide clearer distinction between words. Adding a search for earlier n-grams in a word too, would allow fragments that come at the end of a word to be searched. Also, there is some hesitation in how much the results should be trusted and continuing to add other Medieval Latin texts would further remove biases any one group of text's vocabulary may have toward a certain word. To ensure that the script is working the way desired I could use tile fragments from Westminster, which have been expanded into full text. If the full words returned for a certain fragment of the Westminster tiles overlaps with the word already selected I would have greater confidence that this is a useful tool for the Chertsey tile fragments. 

In further research, the results could be added to by simultaneously searching for the occurrence of two tiles, or fragments, together in a word, which could begin the process of piecing the tiles back together. Words that contained multiple fragments should be more likely to be the word meant in the original tiles. Another interesting direction to take this project would be to look for the presence of the fragments in a more complete set of tiles that were made at a later date. The more complete set of tiles would be the text with which the words are drawn from when searching for the presence of a certain ngram. This would also provide some clues as how to put the fragments together. 