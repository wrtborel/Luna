# Luna — App de controle menstrual

## Arquivos
- `index.html`: aplicativo completo (interface, calendário, registros e lógica local).
- `manifest.json`: configuração de instalação como PWA.
- `sw.js`: cache básico para abrir offline depois da primeira visita.

## Como testar
1. Hospede a pasta em HTTPS (GitHub Pages, Netlify ou Vercel).
2. No iPhone, abra o endereço no Safari.
3. Toque em Compartilhar → Adicionar à Tela de Início.

## Privacidade e limites
Os registros são armazenados no `localStorage` do navegador. Não existe backend nem envio dos registros pelo código. Quem tiver acesso ao aparelho/navegador poderá visualizar os dados. O backup JSON também contém informações pessoais; guarde-o com cuidado.

As previsões são estimativas simples e não devem ser usadas para decisões contraceptivas ou diagnóstico. Ciclos podem variar, especialmente nos primeiros anos. Converse com um responsável de confiança e profissional de saúde se tiver dúvidas ou preocupações.

## Observação técnica
O Service Worker exige hospedagem HTTPS (ou localhost). A primeira abertura precisa de internet para carregar o app; depois, o cache permite uso offline. Para uma publicação final, recomenda-se adicionar ícones PNG próprios ao manifesto.
