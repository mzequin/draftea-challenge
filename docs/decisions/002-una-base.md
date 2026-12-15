# Una sola base

## Contexto

Aceptar la apuesta tiene que debitar el saldo, insertar la apuesta y dejar el outbox en una transacción. Liquidar es recorrer hasta 500.000 apuestas de un mercado.

## Opciones

1. Una Aurora. La apuesta junto al saldo. Un índice parcial por mercado.
2. Dos particiones físicas, una por usuario y otra por mercado, sin foreign key.
3. Microservicios de wallet y de apuestas, con una saga entre los dos.

## Elección

La 1. `bets.account_id` referencia `accounts`. El worker lee `bets` con `market_id` e `id > cursor`. No hay una copia de las apuestas ordenada por mercado.

## Qué se resigna

El índice de un mercado caliente concentra escrituras en el writer. A diez veces el pico ese writer no alcanza, y ahí sí se parte por `user_id`: la misma forma de tablas en cada nodo, no una base distinta por mercado.

## Qué la cambiaría

Un stress test donde el índice por `market_id` no deja meter 12.000 apuestas por segundo, o un requisito de no tocar el writer para armar el recorrido del mercado.
