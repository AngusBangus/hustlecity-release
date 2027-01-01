# Questions players ask

For HustleCity 0.2.5. Something missing? [Ask here](../../issues/new/choose).

## Can I turn off the bleeding and the health rules?

Yes. Take out your phone, open **TRAP** and press **Left** once. That page is **Settings**. Turn **Injuries** off and you have the game's own health back: it brings you back to half by itself, food and medicine do the rest, nothing bleeds, and there is no hospital bill.

Go down and you still wake up at a hospital, without the cash you had on you. **Waking up at a hospital** has a row of its own.

## The speedometer is in my way. Can I hide it?

Yes, on the same Settings page. Nearly every part has its own row there. A switch works at once, and an update leaves it as you set it.

## Can I turn the whole mod off for a while?

Yes. **The whole mod** is the first row of the Settings page. Off, you have the game as it came. Turn it on again and every part is as you had it; your money, stock, turf and people are kept.

## How do I get the outfit bag's shops off my map?

Press `F2` to open the bag, then `6`. Press `6` again to bring them back. The game remembers it.

## My health doesn't come back. Is that a bug?

No, that is the Injuries part. Press `U` for a bandage, or eat something. That brings back most of it. Sleep does the rest and gives you new bandages. Nurses outside the hospitals patch you up for cash. Don't like it? Turn it off, see above.

## The game crashed when I got into a helicopter

That was our speedometer, in the versions before 0.2.0. Update and it is fixed.

Do you also have the separate **Angus Speedo** mod? Take it out. HustleCity has its own speedometer, and the separate one can have the same problem.

## Can I put a drug lab in a Homestead house?

In five of them: Star Island Mansion, Belville House, Salton House, Lake Tallaloko Cabin and Watson Lake House. Go inside, open **TRAP**, then **Spots**, and pick "Set up a drug lab here". Keep your equipment close to the stove. Other Homestead houses don't work yet.

## Is there a version in my language?

English, and a start in Russian: double-click `Language.bat` in the folder you unzipped and pick a number. The pages that are drawn by the mod, like TRAP, and whatever is not translated yet stay English. An update keeps your choice.

## Where did my people's messages go?

Into **Burner**, an app of its own on your phone, since 0.2.5. The game's own Messages is only the game's again. You can answer there, or with `Y` and `I` as before.

## None of my scripts load any more

VISE loads none at all when there are more `.luau` files in `scripts` than `max_scripts` in `vise.ini` allows, and `vise.log` says so. `Install.bat` counts them and raises that number when it has to. If you add more mods later, raise it yourself under `[luau]`; 256 is the most VISE takes.

## Do I lose my progress when I update?

No. Close the game, unzip the new version and double-click `Install.bat`. Still, back up your save first. This is a beta.

## It crashed, or something is broken. What do you need from me?

1. If the game is still running, press **Numpad \*** the moment you see it.
2. Close the game and run `Report a bug.bat` **before you start the game again**. The log is written new at every start.
3. It makes `my-bug-report.txt` and sends nothing. Read it, then [post it here](../../issues/new/choose) and say what you were doing.
