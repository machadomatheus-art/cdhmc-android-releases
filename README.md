# CDHMC — Atualizações do aplicativo Android

Este repositório é o canal oficial de distribuição das atualizações do aplicativo Código de Honra / CDHMC.

## Como o aplicativo consulta versões

As versões publicadas em **GitHub Releases** serão consultadas pelo aplicativo. Cada release deverá conter:

- o APK assinado do aplicativo;
- a tag semântica da versão, por exemplo `v2.0.1`;
- as notas da atualização.

## Regras para publicar uma atualização

1. Incrementar a versão do aplicativo.
2. Gerar o APK assinado com a mesma chave de assinatura da versão instalada pelos membros.
3. Criar uma GitHub Release com uma tag maior que a versão atualmente instalada.
4. Anexar um único APK à Release.
5. Escrever nas notas as mudanças relevantes.

O atualizador integrado validará a versão e o APK antes de abrir o instalador do Android. O aplicativo continuará funcionando normalmente se não houver conexão ou se não existir uma versão nova.

## Aviso importante

Os APKs futuros precisam manter o mesmo `applicationId` (`com.codigodehonra.motoclube`) e a mesma chave de assinatura da versão distribuída aos usuários. Trocar a chave impede a atualização por cima da instalação existente.
