# Setup Studio

**Gerador visual de scripts `.iss` para o Inno Setup**, feito em HTML, CSS e JavaScript. Funciona localmente no navegador e foi pensado para uso pessoal.

O Setup Studio **não compila instaladores**: ele gera o arquivo `.iss`, que deve ser aberto e compilado no Inno Setup para produzir o instalador `.exe`.

## Recursos

- Interface organizada em seis abas: **Projeto**, **Arquivos**, **Aparência**, **Instalação**, **Avançado** e **Gerar ISS**.
- Configuração de nome, versão, fabricante, site e nome do instalador.
- Inclusão dos arquivos de uma pasta de origem, com opção de incluir subpastas.
- Arquivo principal `.exe`, `.html` ou `.htm`.
- Para HTML: abertura pelo navegador padrão ou em janela de aplicativo do **Microsoft Edge** (depende do Edge instalado).
- Ícone `.ico` para o instalador e atalhos.
- Contrato de licença e imagens do assistente de instalação.
- Idioma português (Brasil), inglês ou ambos.
- Destino em Arquivos de Programas, `C:\Nome da empresa`, AppData local ou Documentos.
- Atalhos opcionais na área de trabalho e na pasta do programa no menu Iniciar.
- Atalhos opcionais para **Ler README** e **Desinstalar**.
- Execução opcional do programa e abertura do README ao concluir a instalação.
- Arquivos adicionais como componente opcional.
- Configurações de arquitetura, compactação e privilégios.
- Prévia do script, validação básica e download do `.iss`.
- **Novo projeto**, **Salvar projeto** e **Abrir projeto** em JSON.

## Como usar

1. Abra o arquivo HTML do Setup Studio no **Microsoft Edge** ou **Google Chrome**.
2. Na aba **Projeto**, preencha os dados do programa.
3. Na aba **Arquivos**, informe o **caminho completo da pasta de origem** e o nome do arquivo principal. O arquivo principal deve estar na raiz dessa pasta.
4. Ajuste as opções das abas **Aparência**, **Instalação** e **Avançado**.
5. Na aba **Gerar ISS**, clique em **Validar projeto** e depois em **Baixar .ISS**.
6. Abra o arquivo gerado no **Inno Setup Compiler** e compile.
7. Teste o instalador gerado em um ambiente apropriado antes de utilizá-lo.

### Exemplo

- **Nome:** Preparador de Senha (admportal)
- **Fabricante:** CenterSoft
- **Versão:** 1.0.0
- **Pasta de origem:** `C:\MeusProjetos\Preparador`
- **Arquivo principal:** `Preparador.html`
- **Destino escolhido:** `C:\Nome da empresa`

Nesse exemplo, o destino configurado no script será:

```text
C:\CenterSoft\Preparador de Senha (admportal)
```

> O caminho de instalação efetivo pode ser alterado pelo instalador, conforme suas configurações e opções disponíveis.

## Caminhos e arquivos

- Cole caminhos de pasta, ícone, licença e README **sem aspas externas**. O programa também remove aspas externas ao colar nesses campos.
- O navegador não informa automaticamente o caminho completo de um arquivo escolhido pelo seletor. No campo de arquivo principal, o botão de seleção preenche apenas o **nome**.
- Para abrir ou criar um atalho do README, informe o nome relativo à pasta instalada ou o caminho completo do arquivo. Se estiver fora da pasta de origem, o gerador inclui uma regra para copiá-lo.
- O arquivo `.iss` referencia os caminhos do computador onde será compilado. Mantenha os arquivos acessíveis ao Inno Setup.

## Menu Iniciar e desinstalação

Com a opção de atalho no menu Iniciar habilitada, o script organiza o atalho principal em uma pasta com o nome do programa. O atalho **Ler README** é opcional. A opção de desinstalação gera uma entrada para o menu Iniciar e outra na pasta instalada.

O Inno Setup também gerencia a desinstalação do programa. Dependendo da versão e da apresentação do menu Iniciar pelo Windows, nem todos os atalhos podem ficar visíveis na lista de aplicativos.

## Projetos salvos

Use **Salvar projeto** para baixar um arquivo `.json` com as configurações e o identificador do aplicativo (`AppId`). Use **Abrir projeto** para restaurá-lo. **Novo projeto** limpa os campos e cria um novo `AppId`.

> Guarde o JSON de um aplicativo que será atualizado: reutilizar o mesmo `AppId` ajuda a manter sua identidade entre versões.

## Limitações e cuidados

- A validação é **estrutural**: não confirma se os arquivos existem nem garante que o `.iss` compile em todas as versões do Inno Setup.
- O modo de janela HTML usa o Microsoft Edge e **não converte HTML em executável nativo**.
- O Setup Studio não assina digitalmente o instalador. Para assinatura, é necessário configurar ferramentas e um certificado apropriado no processo de compilação.
- O Windows pode bloquear instaladores desconhecidos ou não assinados. Não desative as proteções do sistema apenas para executá-los.
- Verifique os caminhos, os arquivos incluídos, os atalhos e o processo de desinstalação após compilar.

## Tecnologias

- HTML5
- CSS3
- JavaScript (sem dependências externas no arquivo analisado)
- Inno Setup para compilação do `.iss`

## Privacidade

O Setup Studio é um projeto **local e pessoal**. Os dados preenchidos são utilizados pelo próprio HTML para gerar o script e o arquivo JSON de projeto. Não é necessário publicar o código em repositórios ou usar um servidor para abrir a interface.

---

**Setup Studio** • Documentação de uso pessoal
