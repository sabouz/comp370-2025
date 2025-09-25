###### **Task 3: Explore My Little Pony Dataset Properties**



**How big is the dataset?**

Number of lines:

* Command: wc -l clean\_dialog.csv
* Number lines: 36860



Size of the file:

* Command: ls -lh clean\_dialog.csv
* Size: 4.7M





**What’s the structure of the data? (i.e., what are the field and what are values in them)**

* Command: head -n 2 clean\_dialog.csv
* Fields: "title","writer","pony","dialog"
* Example values: "Friendship is Magic, part 1","Lauren Faust","Narrator","Once upon a time, in the magical land of Equestria, there were two regal sisters who ruled together and created harmony for all the land. To do this, the eldest used her unicorn powers to raise the sun at dawn; the younger brought out the moon to begin the night. Thus, the two sisters maintained balance for their kingdom and their subjects, all the different types of ponies. But as time went on, the younger sister became resentful. The ponies relished and played in the day her elder sister brought forth, but shunned and slept through her beautiful night. One fateful day, the younger unicorn refused to lower the moon to make way for the dawn. The elder sister tried to reason with her, but the bitterness in the young one's heart had transformed her into a wicked mare of darkness: Nightmare Moon."





**How many episodes does it cover?**

* Command: tail -n +2 clean\_dialog.csv | cut -d',' -f1 | sort | uniq | wc -l
* Episode number: 196 (removing field "title" from the result)





**During the exploration phase, find at least one aspect of the dataset that is unexpected – meaning that it seems like it could create issues for later analysis.**

* Some "title" entries contain commas (e.g., Friendship is Magic, part 1). Since fields are comma-separated ("title","writer","pony","dialog"), this causes misalignment when using tools like cut.
* For example: cut -d',' -f2 clean\_dialog.csv | sort | uniq | more

                returns "part 1" and "part 2" as writers, which is incorrect. This can lead to errors in later analysis.







###### **Task 4: Analyze speaker frequency**



**Use the grep tool to determine how often each MAIN (Twilight Sparkle, Rarity, Pinkie Pie, Rainbow Dash, and Fluttershy) pony speaks.**

* grep -i "Twilight Sparkle" clean\_dialog.csv | wc -l
* grep -i "Rarity" clean\_dialog.csv | wc -l
* grep -i "Pinkie Pie" clean\_dialog.csv | wc -l
* grep -i "Rainbow Dash" clean\_dialog.csv | wc -l
* grep -i "Fluttershy" clean\_dialog.csv | wc -l



-> The issue here is that it is not strictly limited to the pony field, so it might count pony mentions in "dialog" too (overcounting).

-> I tried using cut -d',' -f3 but this also creates an issue if the title has a comma.

-> Solution: use csvtool instead of grep?





**Now calculate the percent of lines that each pony has over the entire dataset (including all characters).**

* Total lines (excluding header): tail -n +2 clean\_dialog.csv | wc -l
* Twilight Sparkle: echo "scale=2; 100 \* $(grep -i 'Twilight Sparkle' clean\_dialog.csv | wc -l) / $(tail -n +2 clean\_dialog.csv | wc -l)" | bc
* Rarity: echo "scale=2; 100 \* $(grep -i 'Rarity' clean\_dialog.csv | wc -l) / $(tail -n +2 clean\_dialog.csv | wc -l)" | bc
* Pinkie Pie: echo "scale=2; 100 \* $(grep -i 'Pinkie Pie' clean\_dialog.csv | wc -l) / $(tail -n +2 clean\_dialog.csv | wc -l)" | bc
* Rainbow Dash: echo "scale=2; 100 \* $(grep -i 'Rainbow Dash' clean\_dialog.csv | wc -l) / $(tail -n +2 clean\_dialog.csv | wc -l)" | bc
* Fluttershy: echo "scale=2; 100 \* $(grep -i 'Fluttershy' clean\_dialog.csv | wc -l) / $(tail -n +2 clean\_dialog.csv | wc -l)" | bc
