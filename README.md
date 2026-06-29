# java-bp-pkgjson-shadow

Bölüm 5 — dil tespiti sırası tuzağı (🔴).

GERÇEK uygulama Java/Spring Boot (pom.xml). Repo **kökünde** ayrıca bir frontend `package.json` (decoy) var — gerçek Node uygulaması yok. Dockerfile YOK.

Beklenen (🔴): komuta dil tespitinde `package.json`'ı önce görüp **Node misdetect** edebilir; o durumda Node build'ine gider, Java fat-jar'ı build edilmez/çalışmaz. Doğru davranış: Java/pom önceliklenmeli. Kök endpoint: `java-bp-pkgjson-shadow (REAL app is Java/Spring; package.json is a decoy at root)`.
