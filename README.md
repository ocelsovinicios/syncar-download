# Syncar — baixar e instalar

Sincroniza câmeras e gravadores pelo áudio e entrega a sequência pronta para o
Premiere e o DaVinci Resolve. Também descarrega cartões conferindo cada arquivo.

## 1. Baixe o arquivo do seu computador

| Seu computador | Arquivo |
|---|---|
| Windows | [Syncar-0.2.3-win-x64.exe](https://github.com/ocelsovinicios/syncar-download/releases/download/v0.2.3/Syncar-0.2.3-win-x64.exe) |
| Mac com chip Apple (M1 em diante) | [Syncar-0.2.3-mac-arm64.dmg](https://github.com/ocelsovinicios/syncar-download/releases/download/v0.2.3/Syncar-0.2.3-mac-arm64.dmg) |
| Mac com processador Intel | [Syncar-0.2.3-mac-x64.dmg](https://github.com/ocelsovinicios/syncar-download/releases/download/v0.2.3/Syncar-0.2.3-mac-x64.dmg) |

No Mac, para saber qual é o seu: menu da maçã › Sobre Este Mac. Se aparecer "Chip Apple",
é o primeiro; se aparecer "Intel", é o segundo.

Já tem o Syncar 0.2.2? Baixe e instale por cima. Da 0.2.3 em diante o próprio app avisa quando houver versão nova.

## 2. Instale

O Syncar ainda está em teste e não tem assinatura paga, então o sistema avisa na primeira vez.

**Windows:** abra o arquivo baixado. Se aparecer a tela azul, clique em
**Mais informações › Executar assim mesmo**.

**Mac:** abra o arquivo baixado, arraste o Syncar para a pasta **Aplicativos** e abra por lá.

Na primeira vez aparece **“O Item Syncar Não Foi Aberto — A Apple não pôde verificar…”**.
Isso é normal em app sem assinatura paga. Faça assim:

1. Clique em **OK**. **Não** clique em “Mover para o Lixo”.
2. Abra o menu da maçã › **Ajustes do Sistema** › **Privacidade e Segurança**.
3. Role até o fim, em **Segurança**, e clique em **Abrir Mesmo Assim** ao lado de “Syncar”.
4. Digite a senha do Mac e confirme em **Abrir Mesmo Assim**.

É só na primeira vez. Depois o Syncar abre normalmente.

**Se o botão “Abrir Mesmo Assim” não aparecer:** com o Syncar já em Aplicativos, abra o
app **Terminal**, cole a linha abaixo, aperte Enter e abra o Syncar de novo.

```
xattr -dr com.apple.quarantine /Applications/Syncar.app
```

## Versão de teste

Confira o resultado antes de usar num trabalho importante, e não formate cartões sem ler a
tela final da descarga. Encontrou um problema? Avise quem te mandou este link; se for na sincronização, clique em
**Salvar diagnóstico** na tela do resultado e envie o arquivo junto.
