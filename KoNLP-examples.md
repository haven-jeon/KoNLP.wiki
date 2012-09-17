This page is for showing simple example about KoNLP with some Hangul.

# Introduction to API
## extractNoun 
function for extract Nouns from sentences.
Internally, runs pos tagger and only select Noun from set.


    > library(KoNLP)
    요구된 패키지 rJava를 로드중입니다
    > extractNoun("롯데마트가 판매하고 있는 흑마늘 양념 치킨이 논란이 되고 있다.")
    [1] "롯데마트" "판매"     "흑마늘"   "양념"     "치킨"     "논란"    
    > sapply(c("R은 free 소프트웨어이고, [완전하게 무보증]입니다.", "일정한 조건에 따르면, 자유롭게 이것을 재배포할수가 있습니다."), extractNoun)
     R은 free 소프트웨어이고, [완전하게 무보증]입니다.
    [1,] "R"                                              
    [2,] "free"                                           
    [3,] "소프트웨어"                                     
    [4,] "완전"                                           
    [5,] "무보"                                           
    [6,] "증"                                             
     일정한 조건에 따르면, 자유롭게 이것을 재배포할수가 있습니다.
    [1,] "일정"                                                      
    [2,] "한"                                                        
    [3,] "조건"                                                      
    [4,] "자유"                                                      
    [5,] "이것"                                                      
    [6,] "재배포할수"                                                


## SimplePos09 
This function returns pos tagged terms using KAIST tag set only using 9 main tags.


	> pos <- SimplePos09("롯데마트가 판매하고 있는 흑마늘 양념 치킨이 논란이 되고 있다.")
	> pos
	$롯데마트가
	[1] "롯데마트/N+가/J"

	$판매하고
	[1] "판매/N+하고/J"

	$있는
	[1] "있/P+는/E"

	$흑마늘
	[1] "흑마늘/N"

	$양념
	[1] "양념/N"

	$치킨이
	[1] "치킨/N+이/J"

	$논란이
	[1] "논란/N+이/J"

	$되고
	[1] "되/P+고/E"

	$있다
	[1] "있/P+다/E"

	$.
	[1] "./S"

	> pos$롯데마트가
	[1] "롯데마트/N+가/J"


## SimplePos22
This is similar with SimplePos09 but using somewhat detail 22 tag set. 

	> SimplePos22("롯데마트가 판매하고 있는 흑마늘 양념 치킨이 논란이 되고 있다.")
	$롯데마트가
	[1] "롯데마트/NC+가/JC"

	$판매하고
	[1] "판매/NC+하고/JC"

	$있는
	[1] "있/PX+는/ET"

	$흑마늘
	[1] "흑마늘/NC"

	$양념
	[1] "양념/NC"

	$치킨이
	[1] "치킨/NC+이/JC"

	$논란이
	[1] "논란/NC+이/JC"

	$되고
	[1] "되/PV+고/EC"

	$있다
	[1] "있/PX+다/EF"

	$.
	[1] "./SF"



## MorphAnalyzer
show morph analysis result.

	> MorphAnalyzer("롯데마트가 판매하고 있는 흑마늘 양념 치킨이 논란이 되고 있다.")
	$롯데마트가
	[1] "롯데마트/ncn+가/jcc" "롯데마트/ncn+가/jcs" "롯데마트가/ncn"     
	[4] "롯데마트/nqq+가/jcc" "롯데마트/nqq+가/jcs" "롯데마트가/nqq"     

	$판매하고
	[1] "판매/ncpa+하고/jcj"             "판매/ncpa+하고/jct"            
	[3] "판매/ncpa+하/xsva+고/ecc"       "판매/ncpa+하/xsva+고/ecs"      
	[5] "판매/ncpa+하/xsva+고/ecx"       "판매/ncpa+하/xsva+어/ef+고/jcr"

	$있는
	[1] "있/paa+는/etm" "있/px+는/etm" 

	$흑마늘
	[1] "흑마늘/ncn" "흑마늘/nqq"

	$양념
	[1] "양념/ncn"

	$치킨이
	[1] "치킨/ncn+이/jcc" "치킨/ncn+이/jcs" "치킨/ncn+이/ncn"

	$논란이
	[1] "논란/ncpa+이/jcc" "논란/ncpa+이/jcs" "논란/ncpa+이/ncn"

	$되고
	 [1] "되/nbu+고/jcj"       "되/nbu+이/jp+고/ecc" "되/nbu+이/jp+고/ecs"
	 [4] "되/nbu+이/jp+고/ecx" "되/paa+고/ecc"       "되/paa+고/ecs"      
	 [7] "되/paa+고/ecx"       "되/pvg+고/ecc"       "되/pvg+고/ecs"      
	[10] "되/pvg+고/ecx"       "되/px+고/ecc"        "되/px+고/ecs"       
	[13] "되/px+고/ecx"       

	$있다
	[1] "있/paa+다/ef" "있/px+다/ef" 

	$.
	[1] "./sf" "./sy"



## Tag information
Mindmap of KAIST tag set .

![KAIST_tags](http://dl.dropbox.com/u/8686172/KAIST_tags.png) 
_will provide English version of tag set as soon as possible_

original documentation was taken from [Hannanum reference manual](http://semanticweb.kaist.ac.kr/home/index.php/HanNanum). 


## convertHangulStringToJamos
convert Hangul string to Jamo(Korean alphabet) string. return will be char vector with each syllable.

	> convertHangulStringToJamos("R는 많은 공헌자에의한 공동 프로젝트입니다")
	 [1] "R"      "ㄴㅡㄴ" " "      "ㅁㅏㄶ" "ㅇㅡㄴ" " "      "ㄱㅗㅇ" "ㅎㅓㄴ"
	 [9] "ㅈㅏ"   "ㅇㅔ"   "ㅇㅢ"   "ㅎㅏㄴ" " "      "ㄱㅗㅇ" "ㄷㅗㅇ" " "     
	[17] "ㅍㅡ"   "ㄹㅗ"   "ㅈㅔㄱ" "ㅌㅡ"   "ㅇㅣㅂ" "ㄴㅣ"   "ㄷㅏ" 

## convertHangulStringToKeyStrokes
Hangul string to keyboard strokes(2-bul). 
Strokes char will be full-width ascii character.

	> convertHangulStringToKeyStrokes("R는 많은 공헌자에의한 공동 프로젝트입니다")
	 [1] "R"        "ｓｍｓ"   " "        "ａｋｓｇ" "ｄｍｓ"   " "       
	 [7] "ｒｈｄ"   "ｇｊｓ"   "ｗｋ"     "ｄｐ"     "ｄｍｌ"   "ｇｋｓ"  
	[13] " "        "ｒｈｄ"   "ｅｈｄ"   " "        "ｖｍ"     "ｆｈ"    
	[19] "ｗｐｒ"   "ｘｍ"     "ｄｌｑ"   "ｓｌ"     "ｅｋ"


## HangulAutomata
Convert from Jamo(or keystroke) sequences to Hangul syllables.

      > str <- convertHangulStringToJamos("배포 조건의 상세한것에 대해서는 'license()' 또는 'licence()' 라고 입력해주십시오")
      > str2 <-paste(str, collapse="")
      > str2
      [1] "ㅂㅐㅍㅗ ㅈㅗㄱㅓㄴㅇㅢ ㅅㅏㅇㅅㅔㅎㅏㄴㄱㅓㅅㅇㅔ ㄷㅐㅎㅐㅅㅓㄴㅡㄴ 'license()' ㄸㅗㄴㅡㄴ 'licence()' ㄹㅏㄱㅗ ㅇㅣㅂㄹㅕㄱㅎㅐㅈㅜㅅㅣㅂㅅㅣㅇㅗ"
      > HangulAutomata(str2)
      [1] "배포 조건의 상세한것에 대해서는 'license()' 또는 'licence()' 라고 입력해주십시오"
 

## useSejongDic, useSystemDic

change to Sejong dictionary or System dictionary.

```{R}
useSystemDic()
extractNoun("성긴털제비꽃은 너무 예쁘다.")
SimplePos09("성긴털제비꽃은 너무 예쁘다.")
SimplePos22("성긴털제비꽃은 너무 예쁘다.")
MorphAnalyzer("성긴털제비꽃은 너무 예쁘다.")
 
useSejongDic()
extractNoun("성긴털제비꽃은 너무 예쁘다.")
SimplePos09("성긴털제비꽃은 너무 예쁘다.")
SimplePos22("성긴털제비꽃은 너무 예쁘다.")
MorphAnalyzer("성긴털제비꽃은 너무 예쁘다.")
```

##  mergeUserDic

Function can be usually used for appending new terms to user dictionary.

```{R}
useSystemDic()
# Backup was just finished!
# 13 words were added to dic_user.txt.
mergeUserDic(data.frame("삼성전자", "ncn"))
# 1 words were added to dic_user.txt.
extractNoun("삼성전자에서는 아이폰에 대항할 무기를 준비하고 있다.")
# [1] "삼성전자" "아이폰에" "대항"     "무기"     "준비"    
mergeUserDic(data.frame("아이폰", "ncn"))
# 1 words were added to dic_user.txt.
extractNoun("삼성전자에서는 아이폰에 대항할 무기를 준비하고 있다.")
# [1] "삼성전자" "아이폰"   "대항"     "무기"     "준비" 
```

# Examples

## Wordcloud example
Example will draw wordcloud after analyze Korean famous novel named "광장_최인훈"(can't include novel cause copyright, but you can find other good txt files).
1. read txt file.
2. parse using extractNoun().
3. draw wordcloud with word frequency 

	library(KoNLP)
	library(RColorBrewer)
	library(wordcloud)

	f <- file("광장_최인훈.txt", blocking=F)
	txtLines <- readLines(f)
	nouns <- sapply(txtLines, extractNoun, USE.NAMES=F)
	close(f)

	wordcount <- table(unlist(nouns))
	pal <- brewer.pal(12,"Set3")
	pal <- pal[-c(1:2)]
	wordcloud(names(wordcount),freq=wordcount,scale=c(6,0.3),min.freq=25,
			  random.order=T,rot.per=.1,colors=pal)


![wordcloud](http://dl.dropbox.com/u/8686172/wordcloud.png)

## Korean Twitter Analysis 

```{r}
#referenced from http://www.rdatamining.com/

## @knitr init
library(twitteR)
# 
# n <- 200
# 
# keyword <- "삼성전자"
# 
# keyword <- enc2utf8(keyword)
# 
# rdmTweets <- searchTwitter(keyword,  n)

load(url("http://dl.dropbox.com/u/8686172/twitter.RData"))

nDocs <- length(rdmTweets)



## @knitr preprocess
library(KoNLP)
library(tm)


df <- do.call("rbind", lapply(rdmTweets, as.data.frame))

removeTwit <- function(x) {gsub("@[[:graph:]]*", "", x)}

df$ptext <- sapply(df$text, removeTwit)

removeURL <- function(x) { gsub("http://[[:graph:]]*", "", x)}

df$ptext <- sapply(df$ptext, removeURL)
useSejongDic()
df$ptext <- sapply(df$ptext, function(x) {paste(extractNoun(x), collapse=" ")}) 

#build corpus
myCorpus_ <- Corpus(VectorSource(df$ptext))
myCorpus_ <- tm_map(myCorpus_, removePunctuation)
myCorpus_ <- tm_map(myCorpus_, removeNumbers)
myCorpus_ <- tm_map(myCorpus_, tolower)
myStopwords <- c(stopwords('english'), "rt")
myCorpus_ <-tm_map(myCorpus_, removeWords, myStopwords)



## @knitr eda

myTdm <- TermDocumentMatrix(myCorpus, control=list(wordLengths=c(2,Inf)))

#inspect frequent term
findFreqTerms(myTdm, lowfreq=10)

#inspect associations 
findAssocs(myTdm,'lg',0.25)


## @knitr barplot
library(ggplot2)

termFrequency <- rowSums(as.matrix(myTdm))
termFrequency <- subset(termFrequency,termFrequency>=10)

ggplot(data.frame(term = names(termFrequency), freq=termFrequency), aes(term, freq)) + geom_bar() + coord_flip()


## @knitr wordcloud
#Word Cloud 

library(wordcloud)

m <- as.matrix(myTdm)

wordFreq <- sort(rowSums(m),decreasing=TRUE)

set.seed(375)

pal <- brewer.pal(8,"Dark2")

wordcloud(words=names(wordFreq),freq=wordFreq,min.freq=10,random.order=F, rot.per=.1,colors=pal)



## @knitr hclust
myTdm2<-removeSparseTerms(myTdm,sparse=0.95)
m2<-as.matrix(myTdm2)

distMatrix<-dist(scale(m2))

fit<-hclust(distMatrix,method="ward")

plot(fit)

rect.hclust(fit,k=10)

#(groups<-cutree(fit,k=10))



## @knitr kmeans
m3 <- t(m2)
k <- 4
kmres <- kmeans(m3, k)

round(kmres$centers, digits=3)


for(i in 1:k){
  cat(paste("cluster ", i, " : ", sep=""))
  s <- sort(kmres$centers[i, ], decreasing=T)
  cat(names(s)[1:3], "\n")
  #print(head(rdmTweets[which(kmres$cluster ==i)],n=3))
}


## @knitr kmedoid
library(fpc)
pamResult <- pamk(m3, metric="manhattan")
(k <- pamResult$nc)

pamResult <- pamResult$pamobject
#print cluster medoids

for(i in 1:k){
  cat(paste("cluster",i,":"))
  cat(colnames(pamResult$medoids)[which(pamResult$medoids[i,]==1)],"\n")
  # print tweets in cluster i
  #print(rdmTweets[pamResult$clustering==i])
}
```

![dendrogram](https://dl.dropbox.com/u/8686172/dendrogram_samsung.png)




You can see Korean R meetup video in [here](http://youtu.be/5KsDX0278Js). 