1. https://chocolatey.org/install
2. Starta powershell som admin och använd detta kommando Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
3. om inte steg 2 fungerade använd denna länk och installera https://github.com/git-for-windows/git/releases/download/v2.23.0.windows.1/PortableGit-2.23.0-64-bit.7z.exe
4.om det inte fungerade och du har installerat så gå in på C: disken och skapa en ny mapp som heter tools och flytta över portablegit mappen i tools mappen. 
5. Högerklicka sedan på den här datorn och gå in på egenskaper och gå in på avancerade egenskaper och sedan gå in på miljövariabler och sedan klickar du på ny på den övre rutan. Namnet ska vara C:\tools\portablegit\bin och lägg till.
tryck på ok på alla öppna filer. Starta om powershell som admin
6.
   1 git
   5 mkdir code
   6 cd code
   7 mkdir pyintro
   8 cd pyintro
   9 git init
  10 echo "# python intor" > README.md
  11 ls
  12 git add .
  13 git status
  14 git commit -m "first commit"
  15 git remote add origin https://github.com/simonostensson2001/python.git
  16 git push -u origin master