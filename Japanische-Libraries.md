JUMAN++

    http://nlp.ist.i.kyoto-u.ac.jp/index.php?JUMAN++
    https://github.com/ku-nlp/jumanpp/tree/master
    Morphological analyzer
    A morphological analyzer for Japanese using a language model trained by Recurrent Neural Network Language Model (RNNLM). Its accuracy is much improved comparing to JUMAN or MeCab by considering semantic fluency of word sequence. Formats of grammar, lexicon, output and so on are inherited from JUMAN

    Paper: Hajime Morita, Daisuke Kawahara and Sadao Kurohashi: Morphological Analysis for Unsegmented Languages using Recurrent Neural Network Language Model, Proceedings of EMNLP 2015: Conference on Empirical Methods in Natural Language Processing, pp.2292-2297, (2015.9.17) http://aclweb.org/anthology/D/D15/D15-1276.pdf
    Programmiersprache: Boost C++ Libraries (Version 1.57), gcc (Version 4.9)
    Lizenz: Apache License, Version 2.0
    Unterstützte Sprachen: Japanisch
    NLP-Aufgaben: Segmentierung, POS-Tagging
    F-values:

        Corpus: Kyoto University Text Corpus (Kawahara et al., 2002)

            F-value of word segmentation: 99.15%
            F-value of joint evaluation of word segmentation and POS tagging: 98.70%

        Corpus: Kyoto University Web Document Leads Corpus (Hangyo et al., 2012)

            F-value of word segmentation: 98.37%
            F-value of joint evaluation of word segmentation and POS tagging: 97.68%

        Corpus: Joined Corpus

            F-value of word segmentation: 98.84%
            F-value of joint evaluation of word segmentation and POS tagging: 98.30%

MeCab (Eventuell schon etwas veraltet...)

    https://github.com/taku910/mecab
    Part-of-Speech and Morphological Analyzer
    MeCab is an open source morphological analysis engine developed through the Kyoto University Graduate School of Informatics - Nippon Telegraph and Telephone Corporation Cooperative Research Unit Project.

    Programmiersprache: C++
    Lizenz: GPL (the GNU General Public License), LGPL (Lesser GNU General Public License), or BSD license.
    Paper: J. Nocedal. Updating Quasi-Newton Matrices with Limited Storage (1980), Mathematics of Computation 35, pp. 773-782.
    Paper: D.C. Liu and J. Nocedal. On the Limited Memory Method for Large Scale Optimization (1989), Mathematical Programming B, 45, 3, pp. 503-528.
    F-values:

        Corpus: Kyoto University Text Corpus (Kawahara et al., 2002)

            F-value of word segmentation: 99.07%
            F-value of joint evaluation of word segmentation and POS tagging: 98.58%

        Corpus: Kyoto University Web Document Leads Corpus (Hangyo et al., 2012)

            F-value of word segmentation: 98.22%
            F-value of joint evaluation of word segmentation and POS tagging: 97.51%

        Corpus: Joined Corpus

            F-value of word segmentation: 98.74%
            F-value of joint evaluation of word segmentation and POS tagging: 98.16%

CaboCha

    http://taku910.github.io/cabocha/
    Japanese Dependency Structure Analyzer

    Programmiersprache: C++
    Paper:

        Taku Kudo, Yuji Matsumoto (2003) Fast Methods for Kernel-Based Text Analysis, ACL 2003 in Sapporo, Japan
        Taku Kudo, Yuji Matsumoto (2002) Japanese Dependency Analyisis using Cascaded Chunking, CONLL 2002 in TAIPEI
        工藤 拓, 松本 裕治 (2002) チャンキングの段階適用による係り受け解析, 情報処理学会
        工藤 拓, 松本 裕治 (2001) チャンキングの段階適用による係り受け解析, SIG-NL-142
        工藤 拓, 松本 裕治 (2000) Support Vector Machine による日本語係り受け解析 SIG-NL-138
        工藤 拓, 松本 裕治 (2001) Cascaded Chunking Model における部分解析済み情報の利用 情報処理学会全国大会 2001
        Taku Kudoh, Yuji Matsumoto (2000) Japanese Dependency Analysis Based on Support Vector Machines,EMNLP/VLC 2000

    Lizenz: GNU General Public License, Version 1
    Autor: Taku Kudo -> http://chasen.org/~taku/index.html.en
    F-Value:
    Paper: A Simple Approach to Unknown Word Processing in Japanese Morphological Analysis (Ryohei Sasano, Sadao Kurohashi, Manabu Okumura, 2013)

        http://www.aclweb.org/anthology/I13-1019

KNP

    http://nlp.ist.i.kyoto-u.ac.jp/index.php?KNP
    https://www.snip2code.com/Snippet/1653109/pyKNP-------(---)
    KNP is a system that performs syntax, case, and anaphoric analysis of Japanese sentences.
    Input: output of the analysis result (morpheme string) of the morphological analysis system JUMAN
    Output: the dependency relation, case relation, and anaphoric relation between the clause and the basic phrase

    Programmiersprachen: Perl und Python
    Paper:

        Daisuke Kawahara and Sadao Kurohashi. A Fully-Lexicalized Probabilistic Model for Japanese Syntactic and Case Structure Analysis, In Proceedings of the Human Language Technology Conference of the North American Chapter of the Association for Computational Linguistics (HLT-NAACL2006), pp.176-183, 2006.
        河原大輔, 黒橋禎夫. 自動構築した大規模格フレームに基づく構文・格解析の統合的確率モデル, 自然言語処理, Vol.14, No.4, pp.67-81, 2007.
        Ryohei Sasano and Sadao Kurohashi. A Discriminative Approach to Japanese Zero Anaphora Resolution with Large-scale Lexicalized Case Frames, In Proceedings of the 5th International Joint Conference on Natural Language Processing (IJCNLP2011), pp.758-766, 2011.
        笹野遼平, 黒橋禎夫. 大規模格フレームを用いた識別モデルに基づく日本語ゼロ照応解析, 情報処理学会論文誌, Vol.52, No.12, pp.3328-3337, 2011.

KyTea (sprich: „Cutie“) -> Kyoto Text Analysis Toolkit

    http://www.phontron.com/kytea/
    https://github.com/neubig/kytea

    Feature:

        Word Segmentation: It can separate an unsegmented text stream into appropriate units (words or morphemes) -> very important in languages such as Japanese, which are written without spacing between words
        Tagging: It can estimate the tags for words such as POS tags and pronunciations. For pronunciations, it has the ability to estimate the pronunciation of unknown words -> important because many words are written similar and the meaning only becomes clear through the pronunciation

    Paper: Pointwise Prediction for Robust, Adaptable Japanese Morphological Analysis The 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies (ACL-HLT). Portland, Oregon, USA. June 2011 Autoren: Graham Neubig，Yosuke Nakata, Shinsuke Mori．
    Paper: Word-based Partial Annotation for Efficient Corpus Construction The seventh international conference on Language Resources and Evaluation (LREC 2010). Malta. May 2010. Autoren: Graham Neubig，Shinsuke Mori．
    Programmiersprache: Pearl
    Lizenz: Apache License Version 2
    Unterstützte Sprachen: Chinesisch, Japanisch und ähnliche Sprachen
    F-measure:

        Corpus: Balanced Corpus of Contemporary Written Japanese (BCCWJ) (Maekawa, 2008) (whitepaper, news, and books sections), trained with the CRFSuite toolkit (Okazaki, 2007):

            Joined word segmentation and POS tagging: 98.08%

        Corpus: Balanced Corpus of Contemporary Japanese (BCCWJ), UniDic (Version 1.3.12), Number Dictionary

            Word Segmentation and Pronunciation Estimation: PE 99.26% (while WS is measured with point-wise accuracy: 99.41%)

Jprocessing

    http://jprocessing.readthedocs.io/en/latest/
    https://github.com/kevincobain2000/jProcessing

    Programmiersprache: Python
    Lizenz: Redistributions of source code must retain the copyright notice.
    Autor: Pulkit Kathuria

MaltParser

    http://www.maltparser.org/
    A parser based on the shift-reduce method.

    Programmiersprache: JAVA
    Lizenz: Redistributions of source code must retain the copyright notice.
    Unterstützte Sprachen: language-independent
    Autoren: MaltParser is developed by Johan Hall, Jens Nilsson and Joakim Nivre at Växjö University and Uppsala University, Sweden

Voyant

    Morphological Analysis, Tokenizing
    https://github.com/sgsinclair/Voyant/

    Programmiersprache: Java
    Unterstützte Sprachen: Englisch, Arabisch, Bosnisch, Tschechisch, Kroatisch, Französisch, Hebräisch, Italienisch, Japanisch, Serbisch
    Lizenz: Open-Source, Code available on GitHub, The code is under a GPL3 license, the content of the web application is under a Creative Commons By Attribution license
    Autoren: 小風尚樹 (Naoki Kokaze), 佐藤正尚 (Masanao Sato), 杉浦清人 (Kiyoto Sugiura), 鈴木親彦 (Chikahiko Suzuki), 王一凡 (Yifan Wang), and 永崎研宣 (Kiyonori Nagasaki)

Muraken

    https://github.com/muraken720/parse-japanese
    A Japanese language parser producing NLCST nodes -> https://github.com/syntax-tree/nlcst

    Lizenz: MIT https://github.com/muraken720/parse-japanese/blob/master/LICENSE
    Autor: Kenichiro Murata
    Unterstützte Sprachen: Japanisch

Kagome

    https://github.com/ikawaha/kagome

    Programmiersprache: Golang
    Lizenz: Kagome is licensed under the Apache License v2.0 and uses the MeCab-IPADIC, UniDic dictionary/statistical model. See NOTICE.txt for license details.
    Autor: Nara Institute of Science and Technology (NAIST)

Janome

    https://github.com/mocobeta/janome
    Documentation: http://mocobeta.github.io/janome/en/
    Japanese morphological analysis engine (or tokenizer, pos-tagger)

    Lizenz: Licensed under Apache License 2.0 and uses the MeCab-IPADIC dictionary/statistical model.
    Programmiersprache: Python
    Autor: Nara Institute of Science and Technology (NAIST)
