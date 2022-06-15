# Instalação para Linux (Debian/Ubuntu e derivados)
1. Faça o download do instalador .deb [aqui](https://github.com/patrick-paludo/recker/releases/latest).
2. Execute o seguinte comando para instalar:
```bash
sudo dpkg -i recker_1.0.0_amd64.deb
```
3. Execute o seguinte comando para concluir a instalação das dependências:
```bash
sudo apt install -f
```

# Instalação para Windows
1. Faça o download do instalador .exe para Windows [aqui](https://github.com/patrick-paludo/recker/releases/latest).
2. Execute o instalador como administrador.
3. Avance até a instalação finalizar.
4. No fim da instalação do Recker, será solicitada a instalação do SoX. Efetue a instalação do SoX (sem essa dependência, não será possível iniciar as gravações). 
5. Adicione o SoX no PATH do Windows. Até o momento (v1.0.0), a instalação do Recker não está fazendo essa adição automaticamente (Issue [#6](https://github.com/patrick-paludo/recker/issues/6)).
