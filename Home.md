<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"  
  "http://www.w3.org/TR/html4/loose.dtd">  
<html xml:lang="fr" > 
<head> 
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1"> 
<meta name="generator" content="TeX4ht (http://www.tug.org/tex4ht/)"> 
<meta name="originator" content="TeX4ht (http://www.tug.org/tex4ht/)"> 
<!-- html --> 
<meta name="src" content="Manual-dev.tex"> 
<link rel="stylesheet" type="text/css" href="Manual-dev.css"> 
</head><body 
>
<!--l. 14--><p class="noindent" >
                                                                                                                                                                          
<div class="center" 
>
<!--l. 16--><p class="noindent" >
<!--l. 18--><p class="noindent" >
<div class="minipage"><div class="flushleft" 
>
<!--l. 28--><p class="noindent" >
</div>
                                                                                       
                                                                                       
<!--l. 43--><p class="noindent" >
                                                                                       
                                                                                       
<!--l. 45--><p class="indent" >
# Bienvenue dans le wiki de l'application !                                                                                      
                                                                                                                                                                            
                                                                                       
   <h2 class="likechapterHead"><a 
 id="x1-1000"></a>Table des matières</h2>
   <div class="tableofcontents">
   <span class="chapterToc" >1 <a 
href="#x1-20001" id="QQ2-1-2">Interface graphique</a></span>
<br />   &#x00A0;<span class="sectionToc" >1.1 <a 
href="#x1-30001.1" id="QQ2-1-3">Les diflérents éléments de l&#8217;interface</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >1.1.1 <a 
href="#x1-40001.1.1" id="QQ2-1-4">Entête</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >1.1.2 <a 
href="#x1-50001.1.2" id="QQ2-1-5">Panneau latéral</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >1.1.3 <a 
href="#x1-80001.1.3" id="QQ2-1-8">Barre de fonctionnalités</a></span>
<br />   &#x00A0;<span class="sectionToc" >1.2 <a 
href="#x1-90001.2" id="QQ2-1-9">fonctionnalités clavier</a></span>
<br />   <span class="chapterToc" >2 <a 
href="#x1-100002" id="QQ2-1-10">Serveur</a></span>
<br />   &#x00A0;<span class="sectionToc" >2.1 <a 
href="#x1-110002.1" id="QQ2-1-11">Avant-propos</a></span>
<br />   &#x00A0;<span class="sectionToc" >2.2 <a 
href="#x1-120002.2" id="QQ2-1-12">Discussion concernant la sécurité</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >2.2.1 <a 
href="#x1-130002.2.1" id="QQ2-1-13">Utilisation exclusive du protocole HTTPS</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >2.2.2 <a 
href="#x1-140002.2.2" id="QQ2-1-14">Sécurisation des en-tête HTTP</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >2.2.3 <a 
href="#x1-150002.2.3" id="QQ2-1-15">Protection des mots de passes</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >2.2.4 <a 
href="#x1-160002.2.4" id="QQ2-1-16">Choix de développement : non utilisation de base de données</a></span>
<br />   &#x00A0;&#x00A0;<span class="subsectionToc" >2.2.5 <a 
href="#x1-170002.2.5" id="QQ2-1-17">Avertissement d&#8217;OWASP ZAP et BurpSuite Professional</a></span>
<br />   &#x00A0;<span class="sectionToc" >2.3 <a 
href="#x1-240002.3" id="QQ2-1-24">Intégration de scripts côté serveur</a></span>
   </div>
<!--l. 51--><p class="indent" >
                                                                                       
                                                                                       
                                                                                       
                                                                                       
   <h2 class="chapterHead"><span class="titlemark">Chapitre&#x00A0;1</span><br /><a 
 id="x1-20001"></a>Interface graphique</h2>
   <h3 class="sectionHead"><span class="titlemark">1.1    </span> <a 
 id="x1-30001.1"></a>Les diflérents éléments de l&#8217;interface</h3>
<!--l. 58--><p class="noindent" >
   <h4 class="subsectionHead"><span class="titlemark">1.1.1    </span> <a 
 id="x1-40001.1.1"></a>Entête</h4>
<!--l. 60--><p class="noindent" ><span 
class="LinLibertineTB-tlf-t1-x-x-120">1- Canvas : </span>renvoie à l&#8217;interface de visualistaion et manipulation des fragments.<br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">2- Cr</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">éer un r</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">épertoire : </span>permet de créer un nouvel utilisateur/projet. Une fois créé, renvoie à la
page d&#8217;authentiffcation Rentrer les nouveaux identiffants pour se connecter à la nouvelle
session.<br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">3- Sauvegarder l&#8217;assemblage : </span>permet de sauvegarder l&#8217;assemblage créé dans le canvas à partir des
fragments et de l&#8217;importer sous la forme d&#8217;une entité unique.<br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">4- Log out : </span>permet de quitter la session actuelle.
<!--l. 69--><p class="noindent" >
   <h4 class="subsectionHead"><span class="titlemark">1.1.2    </span> <a 
 id="x1-50001.1.2"></a>Panneau latéral</h4>
<!--l. 70--><p class="noindent" >Le panneau latéral comporte les miniatures et les références des papyrus utilisables pour une session
donnée.
   <h5 class="subsubsectionHead"><a 
 id="x1-60001.1.2"></a>importation des fragments dans le canvas</h5>
<!--l. 72--><p class="noindent" >Pour aficher un fragment dans le canvas : <br 
class="newline" /><br 
class="newline" />1- eflectuer un glisser-déposer de la miniature du fragment d&#8217;intérêt vers le canvas. L&#8217;image afichée
est la version recto-couleur (RCL) du fragment. <br 
class="newline" />
<!--l. 78--><p class="indent" >   <span 
class="LinLibertineTBI-tlf-t1-">Nb : Ceffle fonctionnalit</span><span 
class="LinLibertineTBI-tlf-t1-">é n&#8217;est pas utilisable sur les appareils tactiles. </span><br 
class="newline" /><br 
class="newline" />2- Cliquer sur cette miniature afiche une liste de 4 versions disponible pour le fragment désiré (R/V :
IR/CL). Cliquer sur une des 4 options permet d&#8217;importer la version correspondante du
fragment.
   <h5 class="subsubsectionHead"><a 
 id="x1-70001.1.2"></a>modiffer la version afichée (fragment par fragment)</h5>
<!--l. 83--><p class="noindent" >Cette option permet de visualiser diflérentes version d&#8217;un fragment, sans modiffer la version de
l&#8217;ensemble des fragments afichés dans le canvas.
<!--l. 88--><p class="noindent" >
   <h4 class="subsectionHead"><span class="titlemark">1.1.3    </span> <a 
 id="x1-80001.1.3"></a>Barre de fonctionnalités</h4>
                                                                                       
                                                                                       
<div class="center" 
>
<!--l. 91--><p class="noindent" >
<!--l. 92--><p class="noindent" ><img 
src="barre_fonctio_leg.png" alt="PIC"  
><br /><br />
</div>
<!--l. 96--><p class="noindent" ><span 
class="LinLibertineTB-tlf-t1-x-x-120">1- Best matches : </span>retourne les fragments les plus susceptibles d&#8217;être associés avec le fragment
sélectionné ainsi que les scores de correspondance associés aux fragments retournés. Cliquer sur une
miniature affn d&#8217;importer l&#8217;image correspondante dans le canvas. Les scores sont obtenus via
l&#8217;exécution d&#8217;algorithmes de traitement d&#8217;images. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">2- Mode de visualisation : </span>permet de modiffer la version afichée pour l&#8217;ensemble des fragments
présents dans le canvas. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">3- Dark/light mode : </span>permet de modiffer la couleur du canvas (bleu sombre/blanc). <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">4- D</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">ésassemblage : </span>permet de désassembler un assemblage préalablement généré à partir de
plusieurs fragments. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">5- Rotation vers la droite : </span>permet de faire pivoter le fragment sélectionné vers la droite.
<br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">6- Rotation vers la gauche : </span>permet de faire pivoter le fragment sélectionné vers la gauche.
<br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">7- Remise </span><span 
class="LinLibertineTB-tlf-t1-x-x-120">à l&#8217;</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">échelle :  </span>permet de retrouver la taille que présentaient les fragment au moment de
leur importation dans le canvas. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">8- Zoom avant : </span>eflectue un zoom avant sur l&#8217;ensemble des fragments. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">9- Zoom arri</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">ère : </span>eflectue un zoom arrière sur l&#8217;ensemble des fragments. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">10- Supprimer une image : </span>supprime le fragment sélectionné du canvas. Il est toujours possible de
le ré-importer à partir du panneau latéral. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">11- Treshold : </span>eflectue une opération de seuillage sur le fragment sélectionné et retourne l&#8217;image
obtenue. <br 
class="newline" /><br 
class="newline" /><span 
class="LinLibertineTB-tlf-t1-x-x-120">12- Afichage des m</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">éta-donn</span><span 
class="LinLibertineTB-tlf-t1-x-x-120">ées : </span>Afiche les informations sur la langue et les dimensions du
fragment sélectionné.
<!--l. 121--><p class="noindent" >
   <h3 class="sectionHead"><span class="titlemark">1.2    </span> <a 
 id="x1-90001.2"></a>fonctionnalités clavier</h3>
<!--l. 127--><p class="noindent" >
                                                                                       
                                                                                       
                                                                                       
                                                                                       
   <h2 class="chapterHead"><span class="titlemark">Chapitre&#x00A0;2</span><br /><a 
 id="x1-100002"></a>Serveur</h2>
   <h3 class="sectionHead"><span class="titlemark">2.1    </span> <a 
 id="x1-110002.1"></a>Avant-propos</h3>
<!--l. 132--><p class="noindent" >Cette section est à destination des développeurs. Sera abordé ici : les considérations de sécurité côté
serveur, le protocole d&#8217;intégration de scripts côté serveur, le protocole d&#8217;ajout de fonctionnalités
dans les composants d&#8217;Area côté clients, la gestion des modules et directives d&#8217;AngularJS côté client,
la gestion administrative du serveur.
<!--l. 134--><p class="noindent" >
   <h3 class="sectionHead"><span class="titlemark">2.2    </span> <a 
 id="x1-120002.2"></a>Discussion concernant la sécurité</h3>
<!--l. 136--><p class="noindent" ><span 
class="LinLibertineTI-tlf-t1-x-x-120">Avertissement : les d</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">éveloppeur initiaux ont s</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">écuris</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">é le serveur </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">à l&#8217;aide de paquets et de conffguration de</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">base. Cela ne garantit en aucun cas que le serveur est totalement s</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">écuris</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">é. De plus, cette note de s</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">écurit</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">é</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">concerne uniquement la partie NodeJS. Aucune conffguration n&#8217;a </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">ét</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">é construite pour la partie hardware</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">du serveur, ni pour la partie ffrewall ou tout autre logiciel ext</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">érieur </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">à NodeJS. Les d</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">éveloppeur</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">initiaux ne pourrait </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">être tenu responsable en cas de br</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">èche de s</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">écurit</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">é dans l&#8217;application.</span>
<br 
class="newline" />
<!--l. 138--><p class="noindent" >
   <h4 class="subsectionHead"><span class="titlemark">2.2.1    </span> <a 
 id="x1-130002.2.1"></a>Utilisation exclusive du protocole HTTPS</h4>
<!--l. 140--><p class="noindent" >Le serveur est conffguré pour fonctionner exclusivement en HTTPS ce comportement ne devrait pas
être modiffé.
<!--l. 142--><p class="noindent" >
   <h4 class="subsectionHead"><span class="titlemark">2.2.2    </span> <a 
 id="x1-140002.2.2"></a>Sécurisation des en-tête HTTP</h4>
<!--l. 144--><p class="noindent" >Voici les paramètres de requête ffxé par défaut dans le serveur (paquet
Helmet <span class="footnote-mark"><a 
href="Manual-dev2.html#fn1x3"><sup class="textsuperscript">1</sup></a></span><a 
 id="x1-14001f1"></a>  et
custom) : <br 
class="newline" />
      <ul class="itemize1">
      <li class="itemize">Cache-Control : no-store, no-cache, must-revalidate, proxy-revalidate
      </li>
      <li class="itemize">Pragma : no-cache
      </li>
      <li class="itemize">Expires : 0
      </li>
      <li class="itemize">Surrogate-Control : no-store
      </li>
      <li class="itemize">X-DNS-Prefetch-Control : ofl
      </li>
      <li class="itemize">X-Frame-Options : SAMEORIGIN
      </li>
      <li class="itemize">Strict-Transport-Security : max-age=15552000 ; includeSubDomains
                                                                                       
                                                                                       
      </li>
      <li class="itemize">X-Download-Options : noopen
      </li>
      <li class="itemize">X-Content-Type-Options : nosnifl
      </li>
      <li class="itemize">X-XSS-Protection : 1 ; mode=block
      </li>
      <li class="itemize">Accept-Ranges : bytes
      </li>
      <li class="itemize">ETag : W/"XXXXXXXX"</li></ul>
<!--l. 160--><p class="indent" >   Il s&#8217;agit d&#8217;un en-tête classique avec les éléments de sécurité de base : protection contre les attaques de
type XSS <span class="footnote-mark"><a 
href="Manual-dev3.html#fn2x3"><sup class="textsuperscript">2</sup></a></span><a 
 id="x1-14002f2"></a> ,
CSRF <span class="footnote-mark"><a 
href="Manual-dev4.html#fn3x3"><sup class="textsuperscript">3</sup></a></span><a 
 id="x1-14003f3"></a> ,
vol de cookie et de session. Les paramètres de cet en-tête ne devrait pas être supprimé.
   <h4 class="subsectionHead"><span class="titlemark">2.2.3    </span> <a 
 id="x1-150002.2.3"></a>Protection des mots de passes</h4>
<!--l. 164--><p class="noindent" >Les mots de passe sont hashés dans le serveur à l&#8217;aide de l&#8217;algorithme
Argon2i <span class="footnote-mark"><a 
href="Manual-dev5.html#fn4x3"><sup class="textsuperscript">4</sup></a></span><a 
 id="x1-15001f4"></a> .
Cet algorithme est la nouvelle référence des fonctions de hashage. Sauf choix délibéré celui-ci
devrait être conservé.
   <h4 class="subsectionHead"><span class="titlemark">2.2.4    </span> <a 
 id="x1-160002.2.4"></a>Choix de développement : non utilisation de base de données</h4>
<!--l. 168--><p class="noindent" >Les utilisateurs et les projets sont gérés à l&#8217;aide de ffchier JSON. Étant donné que
le traffc prévu ne sera pas très élevé il n&#8217;a pas été nécessaire de paramétrer des
bases de données. De plus, l&#8217;absence de base de données supprime le risque de
SQLi <span class="footnote-mark"><a 
href="Manual-dev6.html#fn5x3"><sup class="textsuperscript">5</sup></a></span><a 
 id="x1-16001f5"></a> .
Les futures développeur pourront modiffer ce comportement s&#8217;il le souhaite il n&#8217;y a pas de
contre-indication dans la mesure où les règles contenus dans ces ffchiers sont respectés : <a 
href="https://raw.githubusercontent.com/OWASP/CheatSheetSeries/master/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.md" >SQLi
prévention Cheat Sheet</a> <a 
href="https://raw.githubusercontent.com/OWASP/CheatSheetSeries/master/cheatsheets/Query_Parameterization_Cheat_Sheet.md" >Paramétrage Requête</a> <br 
class="newline" />
   <h4 class="subsectionHead"><span class="titlemark">2.2.5    </span> <a 
 id="x1-170002.2.5"></a>Avertissement d&#8217;OWASP ZAP et BurpSuite Professional</h4>
<!--l. 174--><p class="noindent" >
   <h5 class="subsubsectionHead"><a 
 id="x1-180002.2.5"></a>ZAP</h5>
                                                                                       
                                                                                       
<!--l. 176--><p class="noindent" >Zap détecte un seul problème de sécurité : <span 
class="LinLibertineTI-tlf-t1-x-x-120">Inclusion de ffchier source JavaScript inter-domaine </span>son
statut est priorité basse. En eflet, l&#8217;application importe des ffchiers JavaScript depuis d&#8217;autres
domaine que celui du serveur. Cela ne pose pas de problème tant que les conditions suivantes
sont respéctées : <span 
class="LinLibertineTI-tlf-t1-x-x-120">S&#8217;assurer que les ffchiers source JavaScript soient charg</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">és uniquement </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">à</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">partir de sources ffables, et que les sources ne peuvent </span><span 
class="LinLibertineTI-tlf-t1-x-x-120">être contr</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">ôl</span><span 
class="LinLibertineTI-tlf-t1-x-x-120">és par les utilisateurs de</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">l&#8217;application</span>.
<!--l. 178--><p class="indent" >
                                                                                       
                                                                                       
   <h5 class="subsubsectionHead"><a 
 id="x1-190002.2.5"></a>BurpSuite</h5>
<!--l. 182--><p class="noindent" >BurpSuite détecte la même erreur que ZAP. Il retourne en plus une information de type <span 
class="LinLibertineTI-tlf-t1-x-x-120">Input</span>
<span 
class="LinLibertineTI-tlf-t1-x-x-120">returned in response (reffiected)</span>. Cependant il semble s&#8217;agir d&#8217;un faux positif, le problème existe mais
ne semble pas exploitable. Si un future développeur remarque un problème de sécurité lié à cette
issue merci de se référer aux détails suivant :
<!--l. 184--><p class="noindent" >
   <h5 class="subsubsectionHead"><a 
 id="x1-200002.2.5"></a>Issue detail</h5>
<!--l. 186--><p class="noindent" >The value of the URL path fflename is copied into the application&#8217;s response.
<!--l. 188--><p class="noindent" >
   <h5 class="subsubsectionHead"><a 
 id="x1-210002.2.5"></a>Issue background</h5>
<!--l. 190--><p class="noindent" >Reffiection of input arises when data is copied from a request and echoed into the application&#8217;s
immediate response.
<!--l. 192--><p class="indent" >   Input being returned in application responses is not a vulnerability in its own right. However, it
is a prerequisite for many client-side vulnerabilities, including cross-site scripting, open redirection,
content spooffng, and response header injection. Additionally, some server-side vulnerabilities such
as SQL injection are often easier to identify and exploit when input is returned in responses. In
applications where input retrieval is rare and the environment is resistant to automated testing (for
example, due to a web application ffrewall), it might be worth subjecting instances of it to focused
manual testing.
<!--l. 194--><p class="noindent" >
   <h5 class="subsubsectionHead"><a 
 id="x1-220002.2.5"></a>Vulnerability classiffcations</h5>
<!--l. 196--><p class="noindent" ><a 
href="https://cwe.mitre.org/data/definitions/20.html" >CWE-20: Improper Input Validation</a> <br 
class="newline" /><a 
href="https://cwe.mitre.org/data/definitions/116.html" >CWE-116: Improper Encoding or Escaping of Output</a>
<!--l. 199--><p class="noindent" >
   <h5 class="subsubsectionHead"><a 
 id="x1-230002.2.5"></a>Request/Response (ffltered)</h5>
<!--l. 201--><p class="noindent" >Request : GET /secure/interface.htmlajijp5w4f7 HTTP/1.1 <br 
class="newline" />Response : &#x003C;pre&#x003E;Cannot GET /secure/interface.htmlajijp5w4f7&#x003C;/pre&#x003E; <br 
class="newline" />
<!--l. 204--><p class="indent" >
                                                                                       
                                                                                       
   <h3 class="sectionHead"><span class="titlemark">2.3    </span> <a 
 id="x1-240002.3"></a>Intégration de scripts côté serveur</h3>
    
</body></html> 