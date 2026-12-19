# Auditoria de autenticação em laboratório — Kali Linux, Medusa e Metasploitable

Projeto acadêmico da **Digital Innovation One (DIO)** sobre reconhecimento de serviços, autenticação e medidas defensivas em um laboratório virtual autorizado.

> **Escopo ético:** as atividades documentadas devem ocorrer somente em máquinas próprias, isoladas e autorizadas. Este repositório não publica senhas, listas de credenciais nem instruções operacionais de tentativa de acesso. Capturas que contenham dados sensíveis devem ser protegidas antes da publicação.

## Objetivos
- Documentar o ambiente virtual de estudo.
- Registrar o reconhecimento de serviços no laboratório.
- Relacionar os serviços observados e a aplicação DVWA aos riscos de segurança.
- Apresentar evidências visuais sem expor credenciais.
- Identificar medidas de prevenção e aprendizados.

## Ambiente descrito no material
| Componente | Finalidade |
|---|---|
| Kali Linux | Sistema utilizado na atividade |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| DVWA | Aplicação web intencionalmente vulnerável |
| VirtualBox | Virtualização |
| Medusa | Ferramenta estudada no tema de auditoria de autenticação |
| Nmap | Reconhecimento de serviços |

Registre versões e configurações somente quando puder confirmá-las no ambiente utilizado. Não publique endereços, credenciais ou detalhes de redes pessoais.

## Evidências visuais

**As 11 capturas de tela ainda precisam ser adicionadas à pasta `images/`.** Os links abaixo são a relação dos nomes esperados; eles só funcionarão depois que os arquivos forem enviados.

| Arquivo esperado | Descrição |
|---|---|
| `01-ambiente-kali.png` | Ambiente de análise |
| `02-reconhecimento-inicial.png` | Registro visual do reconhecimento |
| `03-varredura-servicos.png` | Identificação de serviços |
| `04-servicos-identificados.png` | Resumo dos serviços observados |
| `05-teste-smb-resultado-redigido.png` | Captura SMB com dados sensíveis ocultados |
| `06-validacao-smb-redigida.png` | Captura de validação com conteúdo sensível ocultado |
| `07-dvwa-login.png` | Página de autenticação da aplicação |
| `08-dvwa-painel.png` | Interface da aplicação no laboratório |
| `09-preparacao-listas-redigida.png` | Preparação com conteúdo sensível ocultado |
| `10-saida-teste-redigida.png` | Saída com dados sensíveis ocultados |
| `11-configuracao-smb-redigida.png` | Configuração com conteúdo sensível ocultado |

Não publique fotos do caderno, senhas, tokens, nomes de contas ou resultados de autenticação que possam expor credenciais. Use somente cópias revisadas e protegidas.

## O que foi documentado
O material escrito descreve a preparação do ambiente, o reconhecimento de serviços, a observação da aplicação DVWA e o estudo de autenticação. O relatório e o diário devem ser completados com as observações que o aluno realmente confirmou durante a prática. Não declare uma etapa como concluída sem evidência correspondente.

## Recomendações defensivas
- Usar senhas longas, exclusivas e não reutilizadas.
- Ativar autenticação multifator quando disponível.
- Aplicar limitação de tentativas e atrasos progressivos.
- Monitorar falhas de autenticação e padrões anormais.
- Desabilitar contas e serviços desnecessários.
- Restringir serviços a redes e usuários autorizados.
- Preferir protocolos criptografados e manter os sistemas atualizados.

## Estrutura
```text
.
├── README.md
├── .gitignore
├── images/                 # Capturas pendentes de envio, após revisão de segurança
├── docs/
│   ├── diario-de-laboratorio.md
│   ├── relatorio-final.md
│   └── como-finalizar-entrega.md
├── evidencias/
│   ├── README.md
│   └── indice.md
└── relatorio/
    ├── README.md
    └── relatorio-final.md
```

## Referências
- [Kali Linux — documentação oficial](https://www.kali.org/docs/)
- [Metasploitable 2 — Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA — projeto oficial](https://github.com/digininja/DVWA)
- [Nmap — documentação](https://nmap.org/book/)
- [GitHub — documentação](https://docs.github.com/pt)

**Autor:** Lucas Teles  
**Plataforma:** Digital Innovation One (DIO)  
**Tema:** Segurança da informação — auditoria de autenticação em laboratório
