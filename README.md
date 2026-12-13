# Sedef lezyonlarında gen ifadesi | GSE54456

[Analiz defteri](Sedef_Analizi.ipynb) · [GEO çalışma kaydı](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE54456) · [GEO2R sonuç tablosu](GSE54456.top.table.tsv)

**Sedef lezyonlarında hangi genlerin ifade düzeyi değişiyor? Örneklerin bir bölümünü analizden çıkardığımızda hangi bulgular korunuyor?**

Bu çalışma, 90 lezyonlu ve 81 normal deri biyopsisinin RNA-seq sayımlarını karşılaştırıyor. Amaç, örnek seçimine duyarlı sonuçları ayırt etmek ve tutarlı değişim gösteren genlerden **IL36G**’yi protein yapısı, hücre tipi ve genetik ilişki verileriyle birlikte incelemek.

## Öne çıkan bulgu

Lezyonlu deride **IL36G** için tahmin edilen ifade düzeyi normal derinin **50,2 katıydı** (log₂FC = +5,649). Gen, 10 alt örneklemin tamamında aynı yönde ve istatistiksel olarak anlamlı kaldı. Hem PyDESeq2 hem de GEO2R sıralamasında ilk 20’ye girdi.

![Normal ve lezyonlu deri örneklerinin ilk iki temel bileşendeki dağılımı](figures/pca.png)

*En değişken 2.000 gen üzerinden hesaplanan ilk iki bileşen varyansın %60,46’sını açıklıyor. Gruplar özellikle PC1 boyunca ayrışıyor.*

| Analiz aşaması | Kayıtlı sonuç |
| --- | ---: |
| Ham sayım matrisindeki gen sayısı | 39.376 |
| Filtreyi geçen ve test edilen gen sayısı | 19.016 |
| Düzeltilmiş p değeri 0,05’in altında olan genler | 15.285 |
| Lezyonlarda ifadesi artan / azalan genler | 7.127 / 8.158 |
| En az 6 tekrarda yönünü ve anlamlılığını koruyan genler | 14.687 (%96,1) |
| 10 tekrarın tamamında ölçütü karşılayan genler | 13.557 |

![Lezyonlu ve normal deri arasındaki ifade farkını ve istatistiksel anlamlılığı gösteren volcano grafiği](figures/volcano.png)

*Pozitif log₂FC lezyonlu deride daha yüksek ifadeyi gösterir. Anlamlı genlerin sayımında ek bir kat değişimi eşiği uygulanmadı.*

## Veri nereden geliyor?

Ana analiz tek bir insan deri dokusu çalışmasına dayanıyor. [GSE54456](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE54456) kaydında 174 örnek bulunuyor (92 lezyonlu, 82 normal). Sayım matrisinde karşılığı olan 171 örnek GSM kimlikleriyle eşleştirildi. [Örnek kaydı](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1315756) biyopsi, poli-A seçimi ve Illumina Genome Analyzer IIx platformuna ilişkin bilgileri içeriyor.

| Kaynak | Analizdeki görevi |
| --- | --- |
| [NCBI GEO ham sayımları · GRCh38.p13](https://ftp.ncbi.nlm.nih.gov/geo/rnaseq_counts/GSE54nnn/GSE54456_raw_counts_GRCh38.p13_NCBI.tsv.gz) | Gen × örnek sayım matrisi |
| [GEO Series Matrix](https://ftp.ncbi.nlm.nih.gov/geo/series/GSE54nnn/GSE54456/matrix/GSE54456_series_matrix.txt.gz) | GSM kimlikleri ve doku etiketleri |
| [NCBI Gene Info](https://ftp.ncbi.nlm.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz) | GeneID değerlerini insan gen sembolleriyle eşleştirme |
| [GEO2R](https://www.ncbi.nlm.nih.gov/geo/geo2r/?acc=GSE54456) | Aynı çalışmanın ikinci bir araçla analizinden alınan TSV çıktısı |

## Analiz akışı

1. **Kalite kontrolü.** Her örnekte toplam okuma ve algılanan gen sayısı incelendi. En az 81 örnekte en az 10 okuma alan genler tutuldu.
2. **Normalizasyon ve PCA.** Örneklerin dağılımları boyut faktörü düzeltmesinden önce ve sonra karşılaştırıldı. Varyans dengeleyici dönüşümün (VST) ardından en değişken 2.000 genle PCA yapıldı.
3. **Diferansiyel ifade.** PyDESeq2 modeli ham filtrelenmiş sayımlarla ve `~Grup` tasarımıyla kuruldu. Normal deri referans alındı. Wald testi sonuçlarına Benjamini–Hochberg düzeltmesi uygulandı (`padj < 0.05`).
4. **Sağlamlık kontrolü.** Her tekrarda grupların %80’i aşağı yuvarlanarak, yerine koymadan seçildi (72 lezyonlu, 64 normal). Model 10 kez yeniden kuruldu. Rastgele sayı üreteci `default_rng(42)` ile başlatıldı.

### İlk 20 gen karşılaştırmasında sıralama neden önemli?

GEO2R dosyasının ilk 20 satırı doğrudan alındığında PyDESeq2 ile **11 gen** ortaktı. PyDESeq2 çıktısında 36 genin hem ham hem düzeltilmiş p değeri sayısal olarak sıfır kaydedildi. Bu değerler tek başına genleri birbirinden ayırmaya yetmiyor.

İki tablo da önce `padj`, ardından `pvalue` artan sırada, eşitliklerde mutlak Wald istatistiği azalan ve son olarak GeneID artan sırada düzenlendi. Böylece **20 genin 19’u** ortak çıktı. Yalnızca PyDESeq2 listesinde **PLBD1**, yalnızca GEO2R listesinde **IL36A** vardı.

GEO2R tablosu normal / lezyonlu yönünde oluşturuldu. Etki büyüklüklerini karşılaştırırken GEO2R log₂FC değerlerinin işareti çevrildi. Bu işlem mutlak Wald istatistiğine dayalı sıralamayı değiştirmiyor.

## Teknolojiler

| Araç ve kayıtlı sürüm | Kullanım |
| --- | --- |
| [Google Colab](https://colab.research.google.com/) · Jupyter Notebook · Python 3.13.18 | Kod, açıklamalar ve grafiklerin aynı defterde yürütülmesi |
| pandas 2.2.3 · NumPy 2.4.6 | TSV okuma, örnek eşleştirme, filtreleme ve rastgele örnekleme |
| PyDESeq2 0.5.4 | Boyut faktörleri, VST, diferansiyel ifade ve Wald testi |
| scikit-learn 1.6.1 | Temel bileşen analizi (PCA) |
| Matplotlib 3.10.0 · seaborn 0.13.2 | Kalite kontrol grafikleri, PCA, kutu grafikleri ve volcano grafiği |
| Python standart kütüphanesi · urllib, gzip, pathlib | Uzak ve sıkıştırılmış dosyaları okuma, dosya yolu kontrolü |

## Colab’da çalıştırma

1. [Google Colab](https://colab.research.google.com/) içinde **Dosya → Not defteri yükle** seçeneğiyle `Sedef_Analizi.ipynb` dosyasını açın.
2. Sol taraftaki Dosyalar paneline `GSE54456.top.table.tsv` dosyasını aynı adla yükleyin. Bu dosya yalnızca GEO2R karşılaştırmasında kullanılır. Diğer üç veri dosyasını kod doğrudan NCBI’dan indirir.
3. **Çalışma zamanı → Tümünü çalıştır** seçeneğini kullanın. Kurulumdan sonra oturum yeniden başlatılırsa hücreleri baştan çalıştırın.
4. Örnek eşleştirmesinde 171 örnek, filtreleme sonunda 19.016 gen ve ortak sıralamada 19/20 eşleşme beklenir.

Defter `google.colab` bileşenleri kullanır. İlk hücre pandas ve PyDESeq2 sürümlerini sabitler. Diğer sürümler kayıtlı oturumu gösterir. Colab ortamı ve NCBI dosyaları zamanla değişebilir.

## IL36G için başvurulan kaynaklar

Aşağıdaki kayıtlar aday genin yorumlanmasında kullanıldı. Bağlantılar analiz defterindeki kaynaklara gider.

| İncelenen konu | Kaynaklar |
| --- | --- |
| Gen kimliği ve konumu | [NCBI Gene · 56300](https://www.ncbi.nlm.nih.gov/gene/56300/) · [HGNC · 15741](https://www.genenames.org/data/gene-symbol-report/#!/hgnc_id/HGNC:15741) |
| Gen ve referans transkript | [Ensembl · ENSG00000136688](https://www.ensembl.org/Homo_sapiens/Gene/Summary?g=ENSG00000136688) · [ENST00000259205](https://www.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000259205) |
| Protein ve üç boyutlu yapı | [UniProt · Q9NZH8](https://www.uniprot.org/uniprotkb/Q9NZH8/entry) · [RCSB PDB · 4IZE](https://www.rcsb.org/structure/4IZE) · [AlphaFold DB](https://alphafold.ebi.ac.uk/entry/Q9NZH8) · [pLDDT verisi](https://alphafold.ebi.ac.uk/files/AF-Q9NZH8-F1-confidence_v6.json) |
| Popülasyon verileri ve işlev kaybı ölçütleri | [gnomAD](https://gnomad.broadinstitute.org/gene/ENSG00000136688?dataset=gnomad_r4) · [UCSC Genome Browser API](https://api.genome.ucsc.edu/getData/track?genome=hg38;track=pliByTranscriptV4_1;chrom=chr2;start=112978005;end=112985658) |
| Varyant ve hastalık kayıtları | [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/variation/2354904/) · [OMIM](https://omim.org/entry/605542) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/30634937/) |
| Hücre tipi ve doku ifadesi | [Human Protein Atlas](https://www.proteinatlas.org/ENSG00000136688-IL36G/single+cell) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC3074475/) |
| Yakın bölgedeki genetik ilişkiler | [GWAS Catalog · rs148755083](https://www.ebi.ac.uk/gwas/variants/rs148755083) · [Püstüler sedef çalışması](https://pubmed.ncbi.nlm.nih.gov/36804966/) · [Psoriasis çalışması](https://pubmed.ncbi.nlm.nih.gov/38757301/) |
| İfade bulgularını karşılaştırmak için yayınlar | [Johnston ve ark., 2011](https://pubmed.ncbi.nlm.nih.gov/21242515/) · [D’Erme ve ark., 2015](https://pubmed.ncbi.nlm.nih.gov/25525775/) · [AKR1B10 çalışması](https://pmc.ncbi.nlm.nih.gov/articles/PMC10002496/) |

## Yorum sınırları ve sonraki adım

Tüm biyopsinin RNA profili, hücre başına ifade değişimi ile dokudaki hücre oranlarının etkisini ayırmaya yetmiyor. Model yalnızca grup bilgisini içeriyor. GEO2R karşılaştırması ve alt örnekleme aynı veri üzerindeki tutarlılığı ölçüyor. IL36G artışının başka bir hasta grubunda tekrarlanıp tekrarlanmadığı ve hangi hücrelerden kaynaklandığı açık sorular. Bunun için bağımsız bir kohort ve hücre tipi düzeyinde veri gerekiyor.

**Yapay zekâ kullanımı.** Kod hazırlama, hata inceleme ve biyolojik yorumlama aşamalarında ChatGPT’den destek alındı. Defterin 5. bölümünde önerilerin kod çıktıları ve kaynak kayıtlarıyla nasıl denetlendiği anlatılıyor.
