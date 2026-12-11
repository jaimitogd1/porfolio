# Licencias de software

Las licencias definen qué puedes hacer con un programa: usarlo, copiarlo, modificarlo o redistribuirlo.

## Tipos de licencia

| Tipo | Ejemplo | Coste | Código fuente |
|------|---------|-------|---------------|
| Software libre (GPL) | LibreOffice | Gratis | Abierto y modificable |
| Propietaria | Microsoft 365 | De pago (suscripción) | Cerrado |
| Freeware | Adobe Acrobat Reader | Gratis | Cerrado |
| Shareware / prueba | WinRAR | Gratis temporalmente | Cerrado |

## Comprobar el software instalado

Con `winget` puedes ver qué programas tienes y buscar alternativas libres:

```cmd
winget list
winget search libreoffice
winget install -e --id TheDocumentFoundation.LibreOffice
```

?> **Nota:** software libre no significa siempre gratuito. "Libre" se refiere a las libertades del usuario (usar, estudiar, modificar y compartir), no al precio.

!> **Aviso:** usar software propietario sin licencia es ilegal. Revisa siempre las condiciones antes de instalar.

## Fuentes consultadas

- [Licencia GPL - GNU](https://www.gnu.org/licenses/gpl-3.0.html)
- [The Document Foundation](https://www.documentfoundation.org/)
