Ce chapitre récapitule les points qui peuvent poser problème, à partir des questions posées lors de l’élaboration et des tests du standard.

## Remarque préalable 
Il faut bien comprendre la définition et le rôle des  divers concepts.  En particulier, le modèle comprend un ensemble d’attributs destinés à fournir une information synthétique sur les découpages paysagers ; la difficulté est bien sûr de trouver le bon niveau de synthèse ou tout du moins un niveau de synthèse raisonnable : il s’agit de fournir à l’utilisateur une information à la fois riche et digeste.
Lors des tests, est apparue une bonne pratique consistant à remplir à plusieurs personnes les attributs d’un ou deux découpages paysagers pour s’assurer d’une compréhension commune de la signification des attributs et d’un niveau de synthèse raisonnable. Si c’est possible, impliquer une personne d’un service utilisateur des données SIG dans cette opération préalable de remplissage ou de validation d’un échantillon peut s’avérer utile. 

## Typologie nationale des unités paysagères
Les unités paysagères portent 2 attributs obligatoires : typeOrographie et dominantePaysagere1 et un attribut facultatif dominantePaysagere2 qui établissent une typologie nationale des UP.
•	**Le découpage des UP doit-il être adapté à la typologie nationale ?** 
Non, le découpage des UP ressort de l’analyse paysagère conduite dans le cadre des atlas. Pour la typologie utilisée dans les données géomatiques, le principe est d’indiquer simplement la caractéristique dominante de l’UP concernant son orographie ou sa géomorphologie (typeOrographie) et son occupation du sol (dominantePaysagere).
Néanmoins, dans le contexte d’un nouvel atlas, la difficulté d’attribuer des dominantes pour une grande proportion d’UP et/ou l’utilisation systématique de 2 dominantes paysagères peut être un indice d’unités paysagères pas assez homogène car trop grandes.

•	**Est-ce qu’il y a des seuils à utiliser pour décider de la caractéristique dominante ? **
Non, cette notion de dominante ne ressort pas d’une logique purement comptable. La sélection de la caractéristique dominante doit s’appuyer sur des données objectives (par exemple un MNT ou une couche de données d’OCS) mais cette décision ressort de l’analyse paysagère, il s’agit d’indiquer la valeur qui caractérise le mieux l’ambiance de l’UP.


## Mots-clefs
•	Règles générales
Les mots-clefs sont à extraire du texte descriptif du découpage paysager. En cas de nouvel atlas, c’est à l’auteur de l’atlas des paysages de sélectionner ces mots-clefs, par exemple en en faisant une liste ou en les indiquant en gras ou en souligné dans le texte descriptif. En cas de mise au standard des données issues d’un atlas existant, la sélection des mots-clés peuvent être à la charge de la cellule SIG du commanditaire de l’atlas, en lien avec le référent paysage des services déconcentrés de l’Etat.
Dans les 2 cas, l’objectif des attributs « motClefGenerique » et « motClef Toponymique » est de donner une information synthétique sur les caractéristiques de l’unité paysagère.
Les règles suivantes sont conseillées :
-	Les mots-clefs peuvent être des noms seuls ou des expressions 
-	Les expressions doivent être courtes (ex : nom + adjectif) et immédiatement com-préhensibles, i.e. l’utilisateur n’a pas besoin de se référer à l’atlas pour saisir leur signification
-	Pour chaque attribut, se limiter si possible à une douzaine de mots ou expressions clefs au maximum. Une limite de 150 caractères semble raisonnable.  Ces limites sont indicatives (elles ont été dépassées à quelques reprises lors de la phase de test)
-	Utiliser les mots-clés pour donner des informations qui n’ont pas été fournies par d’autres attributs, comme le nom de l’UP ou ses dominantes orographique et pay-sagère
-	Les mots clefs génériques peuvent être utilisés pour détailler la typologie nationale (ex : bocage / prairie), pour donner des caractéristiques secondaires, pour informer sur les éléments de paysage les plus fréquents, pour indiquer l’ambiance générale du découpage paysager
-	Les mots-clés toponymiques sont à utiliser par exemple pour les éléments de pay-sage dits « ponctuels » et portant un nom de lieu
-	Dans la mesure du possible, ranger les mots-clés selon leur ordre d’importance : mettre en premier ceux jugés les plus importants
-	Les mots-clefs doivent être écrits en suivant les règles habituelles de la langue française : utilisation de minuscules sauf pour la première lettre d’un nom propre qui doit être écrite en majuscule, utilisation de caractères accentués et de tirets quand c’est nécessaire.

•	**Rôle des mots-clefs toponymiques**
L’objectif n’est pas de donner la liste exhaustive des communes, ni des villages et quartiers (question apparue lors des tests). Ce genre d’information pourra être obtenu par croisement des données de paysage avec d’autres couches (ex : unités administratives). L’objectif est de fournir les toponymes des éléments remarquables ou structurants : sites d’intérêt, cours d’eau traversant le découpage, ville-centre, etc.
 Les mots-clefs toponymiques ont 2 fonctions principales :
-	renseigner un utilisateur général sur les principaux sites d'intérêt, sur les éléments de paysage dits "ponctuels" dans la méthode des atlas paysage. On entend  par utilisateur général un utilisateur qui ne connaît pas forcément le territoire. En pratique, le mot-clef toponymique sera immédiatement parlant s'il s'agit d'un toponyme bien connu (ex : la Loire) ou si c'est un toponyme indiquant la nature du site (ex : mont Beuvray, vallon de la Bassane). Un toponyme totalement inconnu de l'utilisateur peut néanmoins être utile pour le guider dans la lecture de la page de l'atlas correspondant à l'UP (l'inciter à chercher une information considérée comme importante)
-	faciliter les recherches de la part d'un utilisateur "local", i.e. d'un utilisateur connaissant le territoire, par exemple pour trouver les UP concernées par un cours d'eau. Dans ce cas, un toponyme connu seulement localement peut être immédiatement utile.

•	** Duplication ou non des mots-clefs selon les niveaux de découpage**
Donnons l’exemple des unités paysagères et des sous-unités paysagères :
-	Idéalement,  les mots-clefs  génériques de l’UP doivent concerner des caractéris-tiques communes  aux sous-UP qui la composent :   il n’est donc pas conseillé de dupliquer les mots-clés indiqués sur les UP au niveau des sous-UP.  Néanmoins, un problème risque de se poser si dans l’atlas, la description de l’UP ne fait pas appa-raître de caractéristiques communes : dans ce cas, la duplication de certains mots-clefs est envisageable pour faire ressortir au mieux les principales caractéristiques de l’UP
-	Concernant les mots-clefs toponymiques,  c’est logique d’avoir de la duplication ; les mots-clefs toponymiques de l’UP sont normalement une sélection des mots-clefs toponymiques (ou des noms) des sous-UP qui la composent.
Des règles analogues sont à appliquer entre ensembles paysagers et unités paysagères. En résumé, pour les mots-clefs génériques, l'important est de faire ressortir les principales caractéristiques de chaque niveau de découpage paysager en évitant dans la mesure du possible la duplication des informations alors que cette duplication /sélection est logique concernant les mots-clefs toponymiques.

## Attributs temporels sur les découpages paysagers
Chaque niveau de découpage paysager comporte 2 attributs temporels : dateDefinition et dateActualisation.
La date de définition correspond à la date où ce découpage paysager a été défini, c’est-à-dire délimité et/ou nommé, pour la première fois.  La date d’actualisation correspond à la date où ce découpage paysager a été mis à jour. 
La question sous-jacente à ces définitions est de déterminer lors de la révision d’un atlas  quels découpages paysagers ont été simplement actualisés et dans découpages paysagers sont considérés comme complètement nouveaux. Il est proposé d’appliquer la règle suivante : un découpage paysager est considéré comme simplement actualisé s’il conserve au moins une de ses 2 caractéristiques principales : représenter le même territoire ou être nommé de la même façon.

Donnons un exemple : un atlas réalisé le 31/12/2014 est actualisé le 30/06/2025. 
-	Cas 1 :   considérons l’UP A de l’atlas 2025 ; dans l’atlas 2014, il y a une UP homologue  qui a le même nom et/ou qui est située sur le même territoire. Les informations de diagnostic (mots-clefs, description, etc) ont été mises à jour
o	date de définition : 2014-12-31
o	date d’actualisation : 2025-06-30

-	Cas 2 : considérons l’UP B de l’atlas 2025 ; dans l’atlas 2014, il n’y a aucune UP homologue,  soit ayant le même nom, soit étant localisée sur le même territoire
o	date de définition : 2025-06-30
o	date d’actualisation : 
NOTE : on peut considérer qu’une UP est localisée sur le même territoire même en cas d’un changement mineur de géométrie, par exemple pour assurer une bonne topologie des limites.


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 14">
<meta name=Originator content="Microsoft Word 14">
<link rel=File-List
href="file:///C:\Users\dlaurent\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<link rel=themeData
href="file:///C:\Users\dlaurent\AppData\Local\Temp\msohtmlclip1\01\clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:\Users\dlaurent\AppData\Local\Temp\msohtmlclip1\01\clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>FR</w:LidThemeOther>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="true"
  DefSemiHidden="true" DefQFormat="false" DefPriority="99"
  LatentStyleCount="267">
  <w:LsdException Locked="false" Priority="0" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 9"/>
  <w:LsdException Locked="false" Priority="35" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" Priority="10" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" Priority="1" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" Priority="11" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" Priority="22" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" QFormat="true" Name="Normal (Web)"/>
  <w:LsdException Locked="false" Priority="59" SemiHidden="false"
   UnhideWhenUsed="false" Name="Table Grid"/>
  <w:LsdException Locked="false" UnhideWhenUsed="false" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" UnhideWhenUsed="false" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" QFormat="true" Name="TOC Heading"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;
	mso-font-charset:2;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:0 268435456 0 0 -2147483648 0;}
@font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;
	mso-font-charset:2;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:0 268435456 0 0 -2147483648 0;}
@font-face
	{font-family:Cambria;
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
@font-face
	{font-family:Marianne;
	panose-1:2 0 0 0 0 0 0 0 0 0;
	mso-font-charset:0;
	mso-generic-font-family:modern;
	mso-font-format:other;
	mso-font-pitch:variable;
	mso-font-signature:15 0 0 0 3 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:10.0pt;
	margin-left:0cm;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
p.MsoSubtitle, li.MsoSubtitle, div.MsoSubtitle
	{mso-style-priority:11;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Sous-titre Car";
	mso-style-next:Normal;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:10.0pt;
	margin-left:0cm;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:12.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Cambria;
	mso-fareast-theme-font:major-fareast;
	mso-bidi-font-family:Cambria;
	mso-bidi-theme-font:major-bidi;
	color:#5D5DFF;
	letter-spacing:.75pt;
	mso-fareast-language:EN-US;
	mso-bidi-font-style:italic;}
p.MsoListParagraph, li.MsoListParagraph, div.MsoListParagraph
	{mso-style-priority:34;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:10.0pt;
	margin-left:36.0pt;
	mso-add-space:auto;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
p.MsoListParagraphCxSpFirst, li.MsoListParagraphCxSpFirst, div.MsoListParagraphCxSpFirst
	{mso-style-priority:34;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-type:export-only;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:36.0pt;
	margin-bottom:.0001pt;
	mso-add-space:auto;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
p.MsoListParagraphCxSpMiddle, li.MsoListParagraphCxSpMiddle, div.MsoListParagraphCxSpMiddle
	{mso-style-priority:34;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-type:export-only;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:36.0pt;
	margin-bottom:.0001pt;
	mso-add-space:auto;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
p.MsoListParagraphCxSpLast, li.MsoListParagraphCxSpLast, div.MsoListParagraphCxSpLast
	{mso-style-priority:34;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-type:export-only;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:10.0pt;
	margin-left:36.0pt;
	mso-add-space:auto;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:Marianne;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
span.Sous-titreCar
	{mso-style-name:"Sous-titre Car";
	mso-style-priority:11;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-locked:yes;
	mso-style-link:Sous-titre;
	mso-ansi-font-size:12.0pt;
	mso-bidi-font-size:12.0pt;
	font-family:Marianne;
	mso-ascii-font-family:Marianne;
	mso-fareast-font-family:Cambria;
	mso-fareast-theme-font:major-fareast;
	mso-hansi-font-family:Marianne;
	mso-bidi-font-family:Cambria;
	mso-bidi-theme-font:major-bidi;
	color:#5D5DFF;
	letter-spacing:.75pt;
	mso-bidi-font-style:italic;}
span.Sous-titreCar1
	{mso-style-name:"Sous-titre Car1";
	mso-style-priority:11;
	mso-style-unhide:no;
	mso-ansi-font-size:12.0pt;
	mso-bidi-font-size:12.0pt;
	font-family:"Cambria","serif";
	mso-ascii-font-family:Cambria;
	mso-ascii-theme-font:major-latin;
	mso-fareast-font-family:Cambria;
	mso-fareast-theme-font:major-fareast;
	mso-hansi-font-family:Cambria;
	mso-hansi-theme-font:major-latin;
	mso-bidi-font-family:Cambria;
	mso-bidi-theme-font:major-bidi;
	color:#4F81BD;
	mso-themecolor:accent1;
	letter-spacing:.75pt;
	font-style:italic;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-family:"Calibri","sans-serif";
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
.MsoPapDefault
	{mso-style-type:export-only;
	mso-hyphenate:none;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 70.85pt 70.85pt 70.85pt;
	mso-header-margin:36.0pt;
	mso-footer-margin:36.0pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 @list l0
	{mso-list-id:531958186;
	mso-list-type:hybrid;
	mso-list-template-ids:-1931321526 -1861861356 67895299 67895301 67895299 67895299 67895301 67895297 67895299 67895301;}
@list l0:level1
	{mso-level-start-at:0;
	mso-level-number-format:bullet;
	mso-level-text:-;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:18.0pt;
	text-indent:-18.0pt;
	font-family:"Calibri","sans-serif";
	mso-fareast-font-family:Calibri;
	mso-bidi-font-family:"Times New Roman";}
@list l0:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:-24.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l0:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:12.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l0:level4
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:48.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l0:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:84.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l0:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:120.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l0:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:156.0pt;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l0:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:192.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l0:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:228.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l1
	{mso-list-id:542669765;
	mso-list-type:hybrid;
	mso-list-template-ids:457472330 67895297 67895299 67895301 67895297 67895299 67895301 67895297 67895299 67895301;}
@list l1:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:39.0pt;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l1:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:75.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l1:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:111.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l1:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:147.0pt;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l1:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:183.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l1:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:219.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l1:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:255.0pt;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l1:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:291.0pt;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l1:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:327.0pt;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l2
	{mso-list-id:1784380667;
	mso-list-type:hybrid;
	mso-list-template-ids:343840652 67895297 67895299 67895301 67895297 67895299 67895301 67895297 67895299 67895301;}
@list l2:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l2:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l2:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l2:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l2:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l2:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Wingdings;}
@list l2:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Symbol;}
@list l2:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:"Courier New";}
@list l2:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	font-family:Wingdings;}
ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Tableau Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-para-margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:"Calibri","sans-serif";
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
table.MsoTableGrid
	{mso-style-name:"Grille du tableau";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-priority:59;
	mso-style-unhide:no;
	border:solid windowtext 1.0pt;
	mso-border-alt:solid windowtext .5pt;
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-border-insideh:.5pt solid windowtext;
	mso-border-insidev:.5pt solid windowtext;
	mso-para-margin:0cm;
	mso-para-margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	mso-hyphenate:none;
	font-size:11.0pt;
	font-family:"Calibri","sans-serif";
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:Calibri;
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
</style>
<![endif]-->
</head>

<body lang=FR style='tab-interval:35.4pt'>
<!--StartFragment-->

<p class=MsoSubtitle>5.4 ## Dynamiques<o:p></o:p></p>

<p class=MsoNormal style='text-align:justify'>La standardisation des dynamiques
et leur inclusion dans le standard des données géomatiques constitue la partie
la plus ambitieuse de ce document. La classe «<span style='font-family:"Courier New"'>&nbsp;</span>Dynamique<span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>»</span> est fortement recommandée dans le cas des atlas réalisés
post<span style='mso-bidi-font-family:Marianne'>érieurement à la publication de
ce standard et à la refonte de la méthode des atlas de paysage.<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>Cette nouvelle méthode préconise en particulier une comparaison
systématique de l’occupation du sol entre les dates de réalisation de la
version actuelle de l’atlas et de la version précédente.<span
style='mso-spacerun:yes'>  </span><o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'><o:p>&nbsp;</o:p></span></p>

<p class=MsoListParagraph style='margin-left:39.0pt;mso-add-space:auto;
text-align:justify;text-indent:-18.0pt;mso-list:l1 level1 lfo2;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:Symbol;mso-fareast-font-family:
Symbol;mso-bidi-font-family:Symbol'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
style='mso-bidi-font-family:Marianne'>Données d’occupation du sol<o:p></o:p></span></b></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>Les valeurs du standard sont basées sur la classification de la
couverture du sol du standard OCS GE. Ce standard est partiellement mis en
œuvre par le produit OCS GE, le futur référentiel national. Ces données
devraient être disponibles sur tout le territoire français d’ici 2025, sous
forme de 2 couches correspondant aux prises de vues les plus récentes, i.e.
avec écart de 3 ans entre ces 2 couches de données).<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'>Pour les dynamiques d’occupation
du sol, ce standard paysage <span style='mso-spacerun:yes'> </span>fournit les
codes OCS GE correspondants aux valeurs de l’attribut «<span style='font-family:
"Courier New"'>&nbsp;</span>objetEvolution<span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>»</span>.<o:p></o:p></p>

<p class=MsoNormal style='text-align:justify'>Il est recommandé d’utiliser les
données OCS GE lorsqu’elles sont disponibles<span style='font-family:"Courier New"'>&nbsp;</span>:
ces données devraient permettre de détecter la plupart des dynamiques listées
dans le standard Paysage. Certaines valeurs présentes dans le standard OCS GE
sont absentes du produit OCS GE<span style='font-family:"Courier New"'>&nbsp;</span>:
il s’agit en particulier de valeurs plus détaillées correspondant en
particulier à la catégorie «<span style='font-family:"Courier New"'>&nbsp;</span>Formations
herbacées<span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>»</span>. Le recours à d’autres bases de
données, comme le RPG (Registre Parcellaire Graphique) pourra être utile.<o:p></o:p></p>

<p class=MsoNormal style='text-align:justify'>En outre, à court terme, il est
possible d’utiliser d’autres données (exemple CLC), s’il n’y a pas les
millésimes nécessaires d’OCS GE pour observer les dynamiques.<o:p></o:p></p>

<p class=MsoNormal style='text-align:justify'><o:p>&nbsp;</o:p></p>

<p class=MsoListParagraph style='margin-left:39.0pt;mso-add-space:auto;
text-align:justify;text-indent:-18.0pt;mso-list:l1 level1 lfo2;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:Symbol;mso-fareast-font-family:
Symbol;mso-bidi-font-family:Symbol'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
style='mso-bidi-font-family:Marianne'>Dynamiques d’occupation du sol<o:p></o:p></span></b></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>La comparaison systématique de couches de couverture du sol ne
signifie pas qu’il faille fournir l’ensemble des évolutions constatées, ni même
la liste des évolutions numériquement les plus importantes.<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>La recommandation est de sélectionner pour chaque découpage paysager
les changements de couverture du sol ayant l’impact le plus important, le plus
visible sur le paysage. Comme pour la typologie nationale, ce choix n’a pas à
être basé sur une logique purement comptable mais doit ressortir d’une analyse
paysagère.<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'><o:p>&nbsp;</o:p></span></p>

<p class=MsoListParagraph style='text-align:justify;text-indent:-18.0pt;
mso-list:l2 level1 lfo3;mso-hyphenate:auto'><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol'><span style='mso-list:Ignore'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
style='mso-bidi-font-family:Marianne'>Dynamique absente du standard<o:p></o:p></span></b></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>Que faire si une ou plusieurs dynamiques d’un découpage paysager ne
correspondent pas aux valeurs de la liste «</span><span style='font-family:
"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:Marianne'>ObjetEvolution</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>»</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>?<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpFirst style='margin-left:18.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level1 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Calibri","sans-serif";
mso-fareast-font-family:Calibri'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Dans
la mesure du possible, il faut essayer d’utiliser les valeurs de la liste</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>: trouver la valeur qui se rapproche le plus de la dynamique exprimée
dans l’atlas et utiliser l’attribut description pour documenter plus exactement
la dynamique<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:18.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level1 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Calibri","sans-serif";
mso-fareast-font-family:Calibri'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Si
ce n’est vraiment pas possible, l’objet d’évolution de cette dynamique aurait
vocation à être ajouté au standard. Néanmoins, cela supposerait une mise à jour
régulière du standard et un organe de gouvernance pour décider des nouvelles
entrées (ce qui n’est pas encore décidé)</span><span style='mso-bidi-font-family:
"Courier New"'>. </span><span style='mso-bidi-font-family:Marianne'>Il est donc
proposé la solution suivante</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>:<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:48.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level4 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Courier New";mso-fareast-font-family:
"Courier New"'><span style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Utiliser
au moins à titre provisoire la valeur «</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>autre</span><span style='font-family:
"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:Marianne'>» et
utiliser l’attribut description pour documenter la dynamique<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:48.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level4 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Courier New";mso-fareast-font-family:
"Courier New"'><span style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Faire
une demande au CNIG pour ajouter une nouvelle valeur à la liste «</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>ObjetEvolution</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>».<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:48.0pt;mso-add-space:
auto;text-align:justify;mso-hyphenate:auto'><span style='mso-bidi-font-family:
Marianne'><o:p>&nbsp;</o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:83.4pt;mso-add-space:
auto;text-align:justify'><span style='mso-bidi-font-family:Marianne'><o:p>&nbsp;</o:p></span></p>

<p class=MsoListParagraphCxSpLast style='margin-left:39.0pt;mso-add-space:auto;
text-align:justify;text-indent:-18.0pt;mso-list:l1 level1 lfo2;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:Symbol;mso-fareast-font-family:
Symbol;mso-bidi-font-family:Symbol'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
style='mso-bidi-font-family:Marianne'>Texte explicatif<o:p></o:p></span></b></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>Les listes de valeurs TypeEvolution et ObjetEvolution ont pour
vocation de fournir de façon harmonisée et générique les dynamiques à l’œuvre
sur les découpages paysagers du territoire français mais elles ne permettent
pas forcément de décrire de façon suffisamment précise et détaillée la
dynamique.<span style='mso-spacerun:yes'>  </span>Cette description plus fine
de la dynamique est prévue par l’attribut «</span><span style='font-family:
"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:Marianne'>description</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>».<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'>Cet attribut peut être utilisé par exemple</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>:<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpFirst style='margin-left:18.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level1 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Calibri","sans-serif";
mso-fareast-font-family:Calibri'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Pour
indiquer la localisation de la dynamique si celle-ci ne s’applique qu’à une
partie du découpage paysager</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>(ex</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>: terre/mer, Nord/Sud, Est/Ouest, plaine
/ reliefs, autour d’une ville, etc) <o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:18.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level1 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Calibri","sans-serif";
mso-fareast-font-family:Calibri'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Pour
préciser l’objet de la dynamique</span><span style='font-family:"Courier New"'>&nbsp;</span><span
style='mso-bidi-font-family:Marianne'>(voir exemples dans le tableau
ci-dessous)<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:18.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level1 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Calibri","sans-serif";
mso-fareast-font-family:Calibri'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>Pour
indiquer ou préciser le pas de temps de la dynamique dans les cas suivants</span><span
style='font-family:"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:
Marianne'>:<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:48.0pt;mso-add-space:
auto;text-align:justify;text-indent:-18.0pt;mso-list:l0 level4 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Courier New";mso-fareast-font-family:
"Courier New"'><span style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:"Courier New"'><span
style='mso-spacerun:yes'> </span></span><span style='mso-bidi-font-family:Marianne'>si
celle-ci n’a pas été estimée à partir de la date de réalisation de la
précédente version de l’atlas (par exemple, dans le cas de constitution d’un
atlas entièrement nouveau)<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpLast style='margin-left:48.0pt;mso-add-space:auto;
text-align:justify;text-indent:-18.0pt;mso-list:l0 level4 lfo1;mso-hyphenate:
auto'><![if !supportLists]><span style='font-family:"Courier New";mso-fareast-font-family:
"Courier New"'><span style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]><span style='mso-bidi-font-family:Marianne'>si
celle-ci a eu lieu à une période précise (ex</span><span style='font-family:
"Courier New"'>&nbsp;</span><span style='mso-bidi-font-family:Marianne'>:
dynamique liée à une catastrophe naturelle et à son impact sur le paysage)<o:p></o:p></span></p>

<p class=MsoNormal style='text-align:justify'><span style='mso-bidi-font-family:
Marianne'><o:p>&nbsp;</o:p></span></p>


natureEvolution | objetEvolution | description
-- | -- | --
augmentation | energie | Construction de 8 éoliennes
augmentation | zones non bâties | Construction d’un tronçon d’autoroute
augmentation | zones bâties | Constructions de lotissements
diminution | peuplement de feuillus | Régression des vergers
diminution | névés et glaciers | Fonte du glacier X
augmentation | formations arbustives | Embroussaillement de friches agricoles



<p class=MsoListParagraph style='margin-left:83.4pt;mso-add-space:auto;
text-align:justify'><span style='mso-bidi-font-family:Marianne'><o:p>&nbsp;</o:p></span></p>

<!--EndFragment-->
</body>

</html>


## Limites des découpages paysagers
•	**Objectifs des limites**
Cette classe a pour objectif principal d’informer l’utilisateur des données géomatiques sur la précision ou plus exactement sur le manque de précision des limites des découpages paysagers. En particulier les attributs « statutLimite » et « largeurEstimée » sont destinés à servir d’alerte à l’utilisateur ; ils peuvent aussi servir à avoir des représentations cartographiques différenciées selon le statut ou la largeur de la limite.
En outre, documenter le statut, la largeur ou la nature de la limite peut aussi se révéler utile en vue des futures réactualisations de l’atlas, en éclairant les choix faits lors de la délimitation des UP.

•	**Segmentation des limites**
Les limites de découpages paysagers peuvent être segmentées en cas de jonction avec la limite d’un autre découpage paysager ou en cas de changement de valeur d’attribut, comme illustré par l’exemple ci-dessous.


![image](https://github.com/cnigfr/schema-paysage/assets/43961807/52a382ea-9ab8-4350-9b78-807ddcbe213b)

Le contour de l’unité paysagère doit être découpé en 5 limites :
-	[AB]
-	[BC] : il y a un découpage en C à cause d’un changement de valeur d’attributs
-	[CD] : il y a un découpage en D à cause de jonction avec la limite entre les UP n° 2 et n°3
-	[DE] : il y a un découpage en C à cause d’un changement de valeur d’attributs
-	[EA]
Les valeurs numériques (largeurEstimée) indiquées dans cet exemple sont purement fictives.
L’attribut « nature » est laissé volontairement vide sur [BC] et [EA] car dans l’exemple fictif, ces limites ne sont basées sur aucun objet géographique.  

NOTE 1 : Dans cet exemple, une limite administrative est considérée comme une limite franche  du découpage paysager : cela ne signifie pas forcément que les caractéristiques du paysage changent de façon significative entre découpages paysagers frontaliers d’une telle limite mais simplement que cette limite SIG s’appuie sur un objet (relativement) bien défini.

NOTE 2 : Il n’est pas nécessaire de saisir les limites de chaque niveau de découpage paysager ; il  suffit de saisir les limites sur le niveau le plus détaillé.


## Gestion des identifiants 
•	**Identifiant des atlas**
L’identifiant de l’atlas est une chaîne de caractères identifiant de façon unique l’atlas du paysage au sein de l’ensemble des atlas disponibles sur le territoire français
Pour assurer cette unicité, il est proposé d’utiliser le type de codage suivant : intitulé du document + localisation + année de publication :
-	AtlasPaysage_dept_38_2020
-	AtlasPaysage_reg_12_2018
-	ChartePaysage_PNR_Morvan_2024

•	**Identifiant local des découpages paysagers**
Il n’est pas demandé de formalisme particulier pour l’identifiant des découpages paysagers.  Ce choix permet de garder en grande partie les identifiants des découpages paysagers utilisés dans les atlas existant préalablement à la publication du standard. 
Le plus souvent, ces identifiants sont de l’un de ces 3 types :
-	Attribution d’une suite d’entiers (1,2, 3, etc) : cette pratique est fréquente  sur les unités paysagères d’un atlas
-	Utilisation d’un système hiérarchique, utilisant des lettres et des chiffres. Par exemple, une lettre majuscule pour les ensembles paysagers et un entier pour distinguer les unités paysagères d’un même ensemble (ex :  C pour l’ensemble et C3 pour l’unité paysagère)
-	Attribution d’un sigle composé de 3 -4 lettres extraites du nom complet du dé-coupage paysager.
Pour les atlas existant préalablement à la publication du standard, il est possible d’utiliser n’importe lequel des systèmes d’identification ci-dessus. Il faut néanmoins veiller à l’unicité de l’identifiant au sein de la classe de découpage paysager ; en particulier, il faut vérifier de ne pas utiliser 2 fois le même sigle pour des découpages paysagers différents.
Pour les atlas réalisés après la publication du standard et comportant plusieurs niveaux de découpages paysagers, l’utilisation d’un système hiérarchique à base de lettres et de nombres semble la meilleure pratique.  Ce système pourrait  par exemple être basé sur les règles suivantes :
-	pour les ensembles paysagers, utiliser une suite de lettres majuscules : A, B, C, D, etc
-	pour les unités paysagères, utiliser des nombres
o	seuls s’il n’y a pas d’ensemble paysager : 1, 2, 3, 4, 5, 6, 7, 9, 9, 10, etc.
o	en complément de la lettre de l’ensemble paysager, sinon : A1, A2, A3, B1, B2, B3, B4, B5, etc.
-	pour les sous-unités, utiliser des lettres minuscules, en complément de l’identifiant du ou des découpages paysagers de niveau supérieur
o	s’il n’y a pas d’ensembles paysagers : 1a, 1b, 1c,  2a, 2b, 2c, 2d, 2e, 2f, etc.
o	s’il y a des ensembles paysager: A1a, A1b, A1c, A2a, A2b, A2c, A2d, A2e, A2f, etc.


## Choix des documents
Quelles contraintes sur le type et le volume des documents ? 
-	Il n’y a pas de contrainte pratique car le modèle prévoit seulement un lien. On peut donc mettre autant de documents qu’on veut et ce n’est pas un problème de mélanger différents types de documents.  Par exemple, lors des tests, il a été choisi des photos, des blocs-diagrammes, des cartes, des fiches synthétiques.
-	Il est néanmoins conseillé de sélectionner des documents faciles à utiliser:  bonne qualité visuelle (résolution suffisante), pas ou peu de contraintes d’utilisation, documents disponibles dans un format largement utilisé (TIFF, JPEG, PDF, etc)
-	Ne pas forcément mettre toutes les illustrations du découpage paysager ; il faut laisser l’envie d’aller voir l’atlas ; l’atlas reste le document clé
-	Toute la difficulté du standard est de fournir une  bonne synthèse des informations de l’atlas : donner une information assez riche sans noyer l’utilisateur sous trop d’informations. On ne peut pas donner de consignes a priori. C’est l’usage qui décidera.  C’est un sujet sur lequel ce serait intéressant de recueillir l’avis de futurs utilisateurs (ex : plans d’urbanismes, instruction de projets ENR) et d’avoir leurs retours.

