1. [学習システム](#学習システム)
1. [計算式](#計算式)

<!--
## 学習によるゲーム内のメリット
- 読んだ本の進捗を登録することでキャラクターのMPが増加する。
- キャラクターのMPが増加すると、バトル中にMPを消費して属性魔法を使うことができる。
- 属性魔法を使うことで、通常攻撃よりも高いダメージを与えることができる。
-->

## 学習システム
- ユーザーは、仲間になった全てのキャラクターから最大4人を選んでパーティを作る。
- パーティ内のキャラクターにはインデックスが割り振られる。

- 本の進捗を登録することでバーティ内のキャラクターにMPが割り振られる。
- MPの上限はキャラクターの最大魔力量に依存する。
- MPの割り振り方は、ユーザーが自由に決められる。
  - パーティー内に等しく分配する
  - インデックス順に分配する(デフォルト)
    - 先頭のキャラクターのMPがMaxになると、次のキャラクターに割り振られる。
  - パーティ内の全てのキャラクターのMPがMaxになると、MPは割り振られない。(ToDo: MPが無駄にならないような仕様)

## 計算式
- 魔力(MP)
  - 総獲得MP = 読んだページ数 * 5
  - インデックス順にMPを割り振る場合
    ```python
    if (MP_i + gained_MP) > MaxMP_i:
        gained_MP -= MaxMP_i - MP_i
        MP_i = MaxMP_i
        # MP_i+1の処理へ
    elif (MP_i + gained_MP) <= MaxMP_i:
        MP_i += gained_MP
        gained_MP = 0
        # 終了
    ```
  - パーティ内でMPを等しく分配する場合
    ```python
    distributed_MP_tmp = gained_MP / PartySize
    もし、MP_i + distributed_MP_tmp > MaxMP_iであるようなiがあれば:
        そのiに対して、
            gained_MP -= MaxMP_i - MP_i
            MP_i = MaxMP_i
        それ以外のiに対して、
            distributed_MP_tmp = gained_MP / (PartySize - 1)
            MP_i += distributed_MP_tmp
    ```

    