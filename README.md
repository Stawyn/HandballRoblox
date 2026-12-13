![Handball · Multiplayer handball systems for Roblox](.github/readme/hand.svg)

This Roblox project brings together ball control, stamina, goalkeeping, refereeing and a live scoreboard. The Luau modules split player input and visual feedback from the server-side match logic.

## Follow a throw

| Step | Where to look |
| :--- | :--- |
| Read player input | [InputSystem](src/Loader/ReplicatedStorage/Modules/Implementation/InputSystem.luau) |
| Calculate throw power | [ThrowPower](src/Loader/ReplicatedStorage/Modules/Implementation/ThrowPower.luau) |
| Show power to the player | [PowerUI](src/Loader/ReplicatedStorage/Modules/Implementation/PowerUI.luau) |
| Explore ball handling | [ABHBallClient](src/Loader/ReplicatedStorage/Modules/Systems/ABHBallClient.luau) |

## Around the court

- **Match logic** · [Server scripts](src/Loader/ServerScriptService/) and [shared systems](src/Loader/ReplicatedStorage/Modules/Systems/) cover gameplay and match controls.
- **Presentation** · The [celebration interface](Celebration/CelebrationGui/src/) contains the scoreboard, pass markers and shop screens.
- **Project layout** · [default.project.json](default.project.json) maps the root `src` directory into `ServerScriptService`. The [celebration UI](Celebration/CelebrationGui/default.project.json) has its own project mapping.

<details>
<summary><strong>Em português</strong></summary>

Projeto de handebol multiplayer no Roblox. Para acompanhar um arremesso, comece pela entrada do jogador, passe pelo cálculo de força e veja como a interface mostra o resultado. O projeto também reúne sistemas de goleiro, arbitragem, placar e comemorações.

</details>

---

[João Victor Brandini](https://github.com/Stawyn) · [LinkedIn](https://www.linkedin.com/in/joaovictorbrandini/)
