# Ficha de Medidas ANS

Aplicação Android para registar medidas de vestuário nas visitas a clientes da Moldes ANS. A ficha e as fotografias de referência são exportadas juntas num ZIP.

## Funcionalidades

- Fichas de partes superiores e inferiores, com campos adicionais.
- Registo local de fichas e até 15 fotografias por peça.
- Exportação de PDF em A4 e fotografias num ZIP com o nome `Cliente_Referência-Modelo_DD-MM-AAAA.zip`.
- Utilização offline no Android após a instalação.

## Implementação

Os formulários e a exportação usam HTML, CSS e JavaScript. A versão Android usa Java e WebView para reutilizar a interface e integrar a seleção de fotografias e a gravação do ZIP.

As fichas e fotos são cifradas no dispositivo. O ZIP exportado fica sem cifra para poder ser partilhado.

## Estado do projeto

Já foi gerado um APK assinado. A instalação e os fluxos completos ainda aguardam validação num telemóvel. O envio do código fonte para este repositório está pendente.

Código e identidade visual da Moldes ANS. Todos os direitos reservados.
