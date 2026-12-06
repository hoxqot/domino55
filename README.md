# Domino5+5

Fives dominoes for two to four players · Домино «пятёрки» для 2-4 игроков.

## Установка / Installation

### Windows

Скачайте `domino5+5.exe` из [Releases](https://github.com/hoxqot/domino55/releases/latest), запустите и нажимайте «Далее» до «Готово».

Download `domino5+5.exe` from Releases, run it and click Next through to Finish.

### Ubuntu 24.04+, Linux Mint 22+, Debian 13+ (apt repository)

```bash
curl -fsSL https://hoxqot.github.io/domino55/domino55-key.asc | sudo tee /usr/share/keyrings/domino55.asc >/dev/null
echo "deb [signed-by=/usr/share/keyrings/domino55.asc] https://hoxqot.github.io/domino55/ ./" | sudo tee /etc/apt/sources.list.d/domino55.list
sudo apt update
sudo apt install domino55
domino55
```

Если не хотите добавлять ключ, замените вторую строку на
`echo "deb [trusted=yes] https://hoxqot.github.io/domino55/ ./" | sudo tee /etc/apt/sources.list.d/domino55.list`
— apt будет предупреждать, что репозиторий не подписан.

### Debian / Ubuntu / Mint (файл .deb)

Нужен Ubuntu 24.04+, Mint 22+ или Debian 13+ (пакет собран под glibc 2.38).
Скачайте `domino55_1.4a-1_amd64.deb` из Releases и поставьте локально:

```bash
sudo apt install ./domino55_1.4a-1_amd64.deb
domino55
```

### Linux (архив)

```bash
mkdir -p ~/Downloads/domino5plus5
tar -xzf domino5plus5-linux.tar.gz -C ~/Downloads/domino5plus5
cd ~/Downloads/domino5plus5
bash install.sh
```

Игра встанет в `~/DOMINO`, появится ярлык на рабочем столе и пункт в меню.

### Удаление / Uninstall

Пакет из репозитория или `.deb`:

```bash
sudo apt remove domino55
rm -rf ~/.local/share/domino55    # настройки и логи (необязательно)
```

Установка из архива — из распакованной папки (там лежит `install.sh`):

```bash
cd ~/Downloads/domino5plus5 && bash install.sh --uninstall
```

## Download

- [Releases](https://github.com/hoxqot/domino55/releases) — Windows installer, `.deb`, Linux archive
- [itch.io](https://hoxqot.itch.io/domino55) · [GameJolt](https://gamejolt.com/games/domino55/1126247) · [IndieDB](https://www.indiedb.com/games/domino55)

---

## English

Domino5+5 — fives dominoes for two to four players

Domino5+5 is a domino game where the points come from fives. You play with the standard 28-tile set, everyone starts with seven tiles, and you score whenever the numbers on the open ends add up to a multiple of five. A double sitting on an end counts twice.

If you know the Fives family, the layout will look familiar: a cross with one spinner, the way All Fives and Sniff are played. With four players it feels like Seven-Toed Pete — seven tiles each, the whole set dealt, no boneyard, and two fixed partnerships.

Three things make it its own game:

The spinner is a house. A double only becomes the centre of the cross after it has been closed on both sides; before that it is just another tile in the line. And the house itself never adds pips to the score.
A double starts a combo. Play one and you have a few seconds to add more doubles to different ends — up to four in total. If the ends add up to a multiple of five, the chain stays and scores. If not, the extra doubles go back to your hand and only the first one remains. It is the game's replacement for Seven-Toed Pete's extra turn.
The first round opens with 2-3. That is the only tile you can start the very first round with.
A round ends when someone plays their last tile or when the table is blocked — that is a fish, and the smaller hand wins. If the hands are equal it is balls, and nobody scores. Games go to 71 points; the round-end bonus is rounded up, so 11 pips become 3 points. There are a couple of smaller house rules too: a redeal if a hand holds five or more doubles, and an x-5 tile will not go onto the 5-5 double while a normal 5 is open.

You can play with two, three or four players — everyone for themselves, or, at four, as fixed pairs (South–North against West–East) with a team score. Robots can take any seat at levels 0–6, from random play up to a full minimax search. Online you can host a room through the built-in broker, join by code, or simply watch. The interface is in Russian and English, and the full rules are built in.

Installation
Windows — run the installer and click Next through to Finish.

Linux — unpack the archive and run the installer:

bash


mkdir -p ~/Downloads/domino5plus5
tar -xzf domino5plus5-linux.tar.gz -C ~/Downloads/domino5plus5
cd ~/Downloads/domino5plus5
bash install.sh
The game goes into ~/DOMINO, with a desktop shortcut and a menu entry. To remove it:

bash


bash install.sh --uninstall

---

---

## Русский

Domino5+5 — домино «пятёрки» для 2–4 игроков

Domino5+5 — домино, в котором очки приносят пятёрки. Играете стандартным набором из 28 костей, на руках по семь, и получаете очки каждый раз, когда числа на открытых концах дают кратность пяти. Дубль на конце считается за обе половины.

Если вы знакомы с семьёй Fives, раскладка покажется привычной: крест с одним спиннером, как в All Fives и Sniff. А вчетвером игра ближе к Seven-Toed Pete — по семь костей, все 28 разданы, рынка нет, две фиксированные пары.

Своих правил три:

Спиннер — это дом. Дубль становится центром креста только после того, как его закрыли с двух сторон; до этого он обычная кость в цепочке. И сам дом очков за пипсы не приносит.
Дубль запускает комбо. Сыграли дубль — есть несколько секунд, чтобы добавить к разным концам ещё дубли, всего до четырёх. Если концы дают кратность пяти, серия остаётся и приносит очки. Если нет — лишние дубли возвращаются в руку, остаётся только первый. Это наша замена «дополнительному ходу» из Seven-Toed Pete.
Первый раунд начинается с 2-3. Другой костью самую первую партию начать нельзя.
Раунд заканчивается, когда кто-то выложил последнюю кость или когда стол заперт — это рыба, и побеждает меньшая рука. Если руки равны — яйца, очки не получает никто. Партия идёт до 71 очка, награда за раунд округляется вверх: 11 пипсов превращаются в 3 очка. Есть и мелкие домашние правила: пересдача, если в руке пять и больше дублей, и кость x-5 не идёт на дубль 5-5, пока открыт обычный конец 5.

Играть можно вдвоём, втроём или вчетвером — каждый за себя, а на четверых парами (Юг–Север против Запад–Восток) с командным счётом. Робота можно посадить на любое место, уровни 0–6: от случайного хода до полного минимакса. Онлайн — своя комната через встроенный брокер, подключение по коду или режим наблюдателя. Интерфейс на русском и английском, полные правила встроены.

Установка
Windows — запустить установщик и нажимать «Далее» до «Готово».

Linux — распаковать архив и запустить установщик:

bash


mkdir -p ~/Downloads/domino5plus5
tar -xzf domino5plus5-linux.tar.gz -C ~/Downloads/domino5plus5
cd ~/Downloads/domino5plus5
bash install.sh
Игра встанет в ~/DOMINO, появится ярлык на рабочем столе и пункт в меню. Удаление:

bash


bash install.sh --uninstall
