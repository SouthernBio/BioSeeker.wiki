## 1. Conceptos básicos de la biología molecular del gen

Esta guía representa una versión resumida e introductoria de los procesos vinculados a la transcripción y traducción. Para una revisión más detallada y precisa de los procesos descriptos aquí, pueden referirse a libros especializados como [Albert's Molecular Biology of The Cell](https://www.ncbi.nlm.nih.gov/books/NBK21054/).

### 1.1 ¿Qué es un gen?

De acuerdo al contexto en el que uno se esté desenvolviendo, puede encontrar diferentes definiciones para la palabra "gen". A los fines del análisis realizado por BioSeeker, nos referiremos a un gen como una secuencia de nucleótidos (A, T, C y G) que codifica para la síntesis de una molécula de ARN mensajero (mRNA, en inglés), en el proceso comúnmente conocido como TRANSCRIPCIÓN. No profundizaremos en los procesos específicos que toman lugar en la transcripción ya que exceden los propósitos de esta wiki. Pero sí debemos saber que, en un paso posterior, la molécula de ARN mensajero es traducida a una cadena polipeptídica (que luego se convertirá en una proteína) mediante un proceso conocido como TRADUCCIÓN.

### 1.2 ¿Cómo se produce la traducción?

La molécula de ARN mensajero contiene la secuencia de nucleótidos que va a ser traducida a una cadena polipeptídica. Esta cadena está compuesta por aminoácidos individuales, los cuales se unen mediante enlaces químicos de tipo covalente entre sí para conformar el polipéptido final.

Ahora bien, ¿cómo hace la célula para saber qué aminoácidos específicos deben reclutarse e incorporarse al polipéptido a generar? Pues bien, A cada aminoácido le corresponde una secuencia de tres nucleótidos (llamada CODÓN) que codifica para este aminoácido. En la siguiente imagen podrá ver qué aminoácidos se incorporan de acuerdo a la secuencia de nucleótidos del codón:

![Codigo genetico](https://as1.ftcdn.net/v2/jpg/05/00/78/40/1000_F_500784002_2lxmt796iriCYNsLraqU5KpsWe83Ct3P.jpg)

Cuando la célula comienza el proceso de traducción del ARN mensajero, toma grupos de tres nucleótidos (un codón, en resumen) y en base a la secuencia agrega un aminoácido correspondiente. El proceso se repite de forma secuencial hasta que se reconoce un codón de STOP (codón con una secuencia que termina el proceso de traducción).

## 2. Degeneramiento del código genético y *codon usage*

Como pueden apreciar en la tabla brindada anteriormente, hay codones distintos que codifican para el mismo aminoácido. Uno podría pensar que, dado que diferentes codones pueden generar el mismo aminoácido en un polipéptido, a la célula le es indistinto usar uno u otro.

Esto no es así. La realidad es que la célula, con respecto a un grupo de codones sinónimos (esto es, codones que generan el mismo aminoácido), prefiere algunos sobre otros. Esta particularidad se ve reflejada en las tablas de uso de codones (también conocidas como *codon usage* en inglés). 

[Cliqueando en este enlace](https://www.kazusa.or.jp/codon/cgi-bin/showcodon.cgi?species=7227) podrán ver una tabla de *codon usage* correspondiente a *Drosophila melanogaster*, la mosca de la fruta. 

Dicho esto, dado que una célula prefiere ciertos codones sobre otros (configurando así el *codon usage* de la especie), ¿qué efectos podría tener la presencia de codones subóptimos en un gen? Pues bien, una de las consecuencias usuales de la presencia de codones subóptimos en un gen se traduce en una tasa de traducción más lenta, generando asimismo alteraciones en la estructura final de la proteína. Esta traducción más lenta se debe a que la traducción, como cualquier proceso bioquímico, es un fenómeno inherentemente cinético y la maquinaria que participa en la traducción de codones subóptimos se encuentra en menor cantidad/concentración en comparación a la de los codones "normales".

### 2.1 Pares de codones inhibitorios (ICPs) y conservación de los mismos

En ocasiones, estos codones raros que disminuyen la tasa de traducción se conforman en lo que se llaman "pares de codones inhibitorios" (inhibitory codon pairs, ICPs), los cuales configuran pausas en el proceso de traducción. Ahora bien, lo interesante de estos ICPs es que en ocasiones se encuentran altamente conservados entre especies de un mismo género (léase "género" en el sentido taxonómico del término).

### 2.2 Tasa de conservación de ICPs

Suponiendo que existe independencia entre dos codones consecutivos, la tasa de conservación predicha para un par de codones cualquiera puede calcularse como el producto de las tasas de conservación individuales para cada codón que lo conforma. Si la tasa de conservación observada es muy superior a la esperada para un ICP, entonces puede decirse que la célula está trabajando activamente para conservar evolutivamente estos ICPs, dado que tienen un efecto beneficioso sobre las especies.
