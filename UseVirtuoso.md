# Monitor Exceeded maximum number of file descriptors in FD_SET.
http://etutorials.org/Linux+systems/secure+linux-based+servers/Chapter+10.+System+Log+Management+and+Monitoring/Section+10.5.+Using+Swatch+for+Automated+Log+Monitoring/
aptitude install swatch

Fichier /root/.swatchrc
    watchfor /Exceeded maximum number of file descriptors in FD_SET/
        echo=red
        mail addresses=*moi*\@moi.org,subject=Alerte serveur db2
