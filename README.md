# Auditoria de autenticação em laboratório — Kali Linux, Medusa e Metasploitable

Projeto acadêmico da **Digital Innovation One (DIO)** sobre reconhecimento de serviços, autenticação e medidas defensivas em um laboratório virtual autorizado.

> **Escopo ético:** as atividades documentadas devem ocorrer somente em máquinas próprias, isoladas e autorizadas. Este repositório não publica senhas, listas de credenciais nem instruções operacionais de tentativa de acesso. Partes das capturas foram ocultadas para proteger esses dados.

## Objetivos
- Documentar o ambiente virtual de estudo.
- Registrar o reconhecimento de serviços no laboratório.
- Relacionar autenticação SMB/FTP e aplicação web DVWA aos riscos de segurança.
- Apresentar evidências visuais com informações sensíveis ocultadas.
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

A configuração de rede e os endereços privados não são reproduzidos aqui. Consulte as configurações originais do seu laboratório, sem publicar informações que possam identificar redes ou sistemas pessoais.

## Evidências
As capturas de tela fornecidas no pacote original estão organizadas em `images/`. Algumas imagens tiveram regiões inteiras ocultadas porque exibiam nomes de contas, senhas candidatas, comandos de teste ou resultados de autenticação. **Não tente recuperar nem republicar esses dados.**

| Arquivo | Descrição |
|---|---|
| [01 — Ambiente Kali](images/01-ambiente-kali.png) | Tela do ambiente de análise |
| [02 — Reconhecimento inicial](images/02-reconhecimento-inicial.png) | Registro visual do reconhecimento |
| [03 — Varredura de serviços](images/03-varredura-servicos.png) | Evidência de identificação de serviços |
| [04 — Serviços identificados](images/04-servicos-identificados.png) | Resumo visual dos serviços observados |
| [05 — Evidência SMB redigida](images/05-teste-smb-resultado-redigido.png) | Captura com dados sensíveis ocultados |
| [06 — Validação FTP redigida](images/06-validacao-smb-redigida.png) | Captura com conteúdo de autenticação ocultado |
| [07 — Login DVWA](images/07-dvwa-login.png) | Página de autenticação da aplicação |
| [08 — Painel DVWA](images/08-dvwa-painel.png) | Interface da aplicação no laboratório |
| [09 — Preparação redigida](images/09-preparacao-listas-redigida.png) | Comandos e dados sensíveis ocultados |
| [10 — Saída redigida](images/10-saida-teste-redigida.png) | Resultado e credenciais ocultados |
| [11 — Configuração redigida](images/11-configuracao-smb-redigida.png) | Conteúdo sensível ocultado |

## O que foi observado
O material visual registra etapas de preparação do ambiente, reconhecimento de serviços, observação da aplicação DVWA e atividades relacionadas a autenticação. Os resultados detalhados foram deliberadamente omitidos para não expor credenciais. O pacote não comprova, por si só, todas as etapas solicitadas no desafio; por isso, a seção de FTP e os resultados devem ser descritos com base no que o aluno efetivamente executou e consegue confirmar.

## Recomendações defensivas
- Usar senhas longas, exclusivas e não reutilizadas.
- Ativar autenticação multifator quando disponível.
- Aplicar limitação de tentativas e atrasos progressivos.
- Monitorar falhas de autenticação e padrões anormais.
- Desabilitar contas e serviços desnecessários.
- Restringir SMB e FTP a redes e usuários autorizados.
- Preferir protocolos criptografados e manter os sistemas atualizados.

## Estrutura
```text
.
├── README.md
├── images/                 # Capturas do laboratório, com dados sensíveis ocultados
├── docs/
│   ├── diario-de-laboratorio.md
│   └── relatorio-final.md
├── evidencias/             # Índice inicial de evidências
└── relatorio/              # Modelos complementares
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
