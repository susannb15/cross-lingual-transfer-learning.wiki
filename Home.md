# DATA
## DE Wikipedia
Average sentence length of Wikipedia: 15.307692307692308

Most common words in Wikipedia: [('der', 37692107), ('und', 30308189), ('die', 22311233), ('in', 22255489), ('von', 14906763), ('den', 10872509), ('des', 10847730), ('im', 10071944), ('mit', 8975642), ('dem', 7205673), ('er', 6678509), ('das', 6638634), ('für', 6476150), ('als', 6366424), ('wurde', 6015610), ('zu', 5984934), ('ist', 5893142), ('auf', 5663895), ('eine', 5492910), ('ein', 5256055)]

## TIGER
Average sentence length of Tiger: 5.5

Most common words in Tiger: [(',', 43659), ('.', 41057), ('der', 26771), ('die', 24459), ('und', 16282), ('in', 13720), ('den', 9688), ("''", 8811), ('``', 8809), ('von', 8267), ('zu', 7140), ('mit', 6277), ('das', 6078), ('auf', 5987), ('des', 5911), ('fÃ¼r', 5859), ('sich', 5585), ('Die', 5562), ('nicht', 5143), ('im', 5138)]

# EXPERIMENTS

| MODEL | TRAIN PPL | VALID PPL |
| --------- | --------- | --------- |
| DE-unfrozen | 8 | 5000 |
| ES-unfrozen | 33 | 11,420 |
| DE-freeze only last layer | 11 | 2254 |
| ES-freeze only last layer | 290 | 9900 |
| DE-train only wte | 51 | 1980 |
| ES-train only wte | 4120 | 25,745 |
| DE-train wte + lm head | 40 | 10,971 |
| ES-train wte + lm head | 94 | 32,649 |


![checkpoints_testsents](https://user-images.githubusercontent.com/52704299/213437687-b3123114-01b7-4ff8-9c06-c639fd353358.png)

Performance of individual checkpoints on 100 labeled test sentences. 

![checkpoints_ppl](https://user-images.githubusercontent.com/52704299/213437714-1f69e3e7-c51c-4644-8322-cc90644e9d76.png)

Perplexity of individual checkpoints on each test set (wikipedia, tiger and 10kGNAD/German News corpus). 


## DE trained from scratched on diverse data

The model is trained on 70% of the Wikipedia dataset (same as the "normal" DE model) and a 90% fraction of the datasets originally ment for only validation: Tiger, 10kGNAD (news corpus), Europarl.
The model is trained for 20 epochs (= 122400 steps). Best eval perplexities for the validation datasets (remaining 10% of the datasets mentioned above + 5% of wikipedia) are:

| DATASET | PPL (at 45k steps) |
| --------- | --------- | 
| Wikipedia | 48 |
| Tiger | 792 |
| 10kGNAD | 231 |
| Europarl | 326 |

# LINKS

https://wandb.ai/susannb/huggingface?workspace=user-susannb




