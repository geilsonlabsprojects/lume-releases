# Lume para Android

[Site](https://lume-web-bice.vercel.app/) · [Central de downloads](https://lume-web-bice.vercel.app/download) · [Pré-lançamentos](https://github.com/geilsonlabsprojects/lume-releases/releases)

Estes APKs são testes com assinatura de desenvolvimento. Ainda não há versão estável. Prefira o primeiro da lista. Os antigos podem ter falhas já corrigidas. Apenas o aplicativo, as notas e os dados de verificação são distribuídos aqui.

## Instalação

1. Use Android 8 ou superior. Escolha o APK e confira o SHA-256 indicado no arquivo ao lado. No Windows use Get-FileHash e no Linux use sha256sum com o nome do arquivo.
2. Confira o pacote `br.lume.pesquisa` e o certificado de teste por um canal independente. SHA-256 do certificado de teste atual — `b58bca7a6fde38eb0a7512cb61d111113228b9928a2f0e9f672797570fbae83a`.
3. Mantenha o Play Protect ativo e siga as confirmações do Android. Se houver divergência ou o sistema recusar a instalação, interrompa. Não apague o app para forçar uma instalação. Isso pode apagar os dados locais. A versão estável poderá ter assinatura diferente.
4. Evite consultas sensíveis. A pesquisa online envia termos aos serviços consultados. Consulte a [privacidade](https://lume-web-bice.vercel.app/privacy).

Para migrar da versão 0.8 ou anterior, baixe manualmente a 0.9. Depois, use Configurações → Verificar atualizações. O Android pede sua confirmação.

## Como conferir a versão

Em Configurações, confira a versão e o canal de teste. Se houver uma atualização, leia as notas antes de baixar. Volte a Verificar atualizações, escolha Verificar APK e selecione o arquivo baixado. Só prossiga se a verificação for bem-sucedida. A instalação exige sua confirmação.

[Lista de SHA-256 de todos os APKs](SHA256SUMS) · [Versão atual do canal de teste](test-manifest.json) · [Histórico em JSON](tests.json)

O SHA-256 permite detectar alteração do arquivo. Confira também a assinatura do aplicativo. Se o serviço estiver fora do ar, a pesquisa continua disponível.

## Arquivo de testes

- [Lume 0.10.1 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.10.1-teste/android/Lume-0.10.1-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.10.1-teste/android/Lume-0.10.1-teste.apk.sha256) — Atalhos para conectar o notebook na tela inicial e em Configurações. Ajustes de movimento, transparência e leitura. A conexão abre no navegador e é experimental (18+). Assinatura de desenvolvimento.
- [Lume 0.10 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.10-teste/android/Lume-0.10-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.10-teste/android/Lume-0.10-teste.apk.sha256) — Verificação diária opcional de atualizações, vídeos e acesso ao chat pelo navegador. O pareamento com notebook é experimental e depende da rede e de WebGPU. Assinatura de desenvolvimento.

- [Lume 0.9 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.9-teste/android/Lume-0.9-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.9-teste/android/Lume-0.9-teste.apk.sha256) — Galeria compacta com endereço e créditos ao tocar. Animações leves e verificação de atualizações no canal de teste. Assinatura de desenvolvimento.
- [Lume 0.8 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.8-teste/android/Lume-0.8-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.8-teste/android/Lume-0.8-teste.apk.sha256) — Documentos, livros, mapas, pesquisa acadêmica e novas fontes de notícias. Resumo local por blocos para textos longos. Melhorias em PDFs e comparação de fontes.
- [Lume 0.7.5 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.5-teste/android/Lume-0.7.5-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.5-teste/android/Lume-0.7.5-teste.apk.sha256) — Fila curta para a IA, mensagens mais simples e histórico desligado por padrão quando você ainda não fez uma escolha. O chat continua com trechos das fontes se a IA estiver ocupada.
- [Lume 0.7.4 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.4-teste/android/Lume-0.7.4-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.4-teste/android/Lume-0.7.4-teste.apk.sha256) — Espera ampliada para a fila da IA opcional em Chat e Explicar. A disponibilidade depende de configuração e cota. Sem resposta, a seleção local continua funcionando.
- [Lume 0.7.3 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.3-teste/android/Lume-0.7.3-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.3-teste/android/Lume-0.7.3-teste.apk.sha256) — Chat e Explicar com integração opcional à Hugging Face. Geração online desativada por falta de rota gratuita. Retorno automático à seleção local e detecção de alguns formatos de chave.
- [Lume 0.7.2 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.2-teste/android/Lume-0.7.2-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.2-teste/android/Lume-0.7.2-teste.apk.sha256) — Assistente de pesquisa com Chat, Explicar e Resumir. Seleção local de trechos e links para as fontes. Sem geração livre de texto. Perguntas fora dos guias consultam bases online.
- [Lume 0.7.1 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.1-teste/android/Lume-0.7.1-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7.1-teste/android/Lume-0.7.1-teste.apk.sha256) — Busca com OR, sugestões por assunto, comparação de fontes, Wikivoyage e Wikisource. Seleção de bases e filtros de citações revisados.
- [Lume 0.7 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7-teste/android/Lume-0.7-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.7-teste/android/Lume-0.7-teste.apk.sha256) — Nova classificação de resultados, filtros por termos e domínio, sugestões e busca no Wikilivros e Wikcionário.
- [Lume 0.6 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.6-teste/android/Lume-0.6-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.6-teste/android/Lume-0.6-teste.apk.sha256) — Navegação integrada em navegadores compatíveis, categorias, sugestões locais, leitura de trechos e histórico opcional de links.
- [Lume 0.5.1 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.5.1-teste/android/Lume-0.5.1-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.5.1-teste/android/Lume-0.5.1-teste.apk.sha256) — Chat, Resumir e Explicar mostram “Em breve”. A IA ainda está desativada.
- [Lume 0.5 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.5-teste/android/Lume-0.5-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.5-teste/android/Lume-0.5-teste.apk.sha256) — Cálculos locais, atalhos de serviços e widget Android.
- [Lume 0.4 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.4-teste/android/Lume-0.4-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.4-teste/android/Lume-0.4-teste.apk.sha256) — Busca mista, filtros de domínio e biblioteca de páginas.
- [Lume 0.3 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.3-teste/android/Lume-0.3-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.3-teste/android/Lume-0.3-teste.apk.sha256) — Busca externa e filtro de fontes oficiais.
- [Lume 0.2 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.2-teste/android/Lume-0.2-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.2-teste/android/Lume-0.2-teste.apk.sha256) — Pesquisa em várias bases e seleção de trechos no aparelho.
- [Lume 0.1 · APK](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.1-teste/android/Lume-0.1-teste.apk) · [SHA-256](https://raw.githubusercontent.com/geilsonlabsprojects/lume-releases/v0.1-teste/android/Lume-0.1-teste.apk.sha256) — Primeiro protótipo Android com guias e referências.
