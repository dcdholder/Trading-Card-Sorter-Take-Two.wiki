# General Technical Overview

The overall card sort on the device end consists of six components – request handling, the physical imaging/sorting operation, card recognition (identifying the card you are presented with from a list of known cards), ordering generation (where the type of sort and the collection of cards to be sorted are considered together to determine the order in which the individual cards should be sorted within the deck), and the sorting (where the sort order is converted into an optimal set of physical sorting instructions/actions according to various characteristics of the deck to be sorted). Finally, an integration layer glues the API layer to the other components.

On the software side, this requires some sort of administration console to allow an end-user to customize and issue sorting jobs. This console must then communicate with a server running on the sorting machine, which must then perform all the heavy computing needed to identify and generate an optimal (fast) sorting order for the physical sorting mechanism, based on photographs taken of the individual cards in the deck inserted into the mechanism. Both the ordering and sort steps require the server to remain in wired communication with a separate controller driving the various analog and digital control and feedback mechanisms on the mechanical side.

On the mechanical side, the first step consists of circulating through cards in a tray to photograph them, and the second step consists of circulating cards to and from multiple trays in assorted order until the cards form one sorted deck in the input tray.

# Request Handling API

The system must be able to handle requests for new jobs, cancellation of the current sort job (including the return of all cards to the main tray), job pausing and resuming (for debugging purposes, if nothing else), and requests for progress updates. "Handling" in this sense consists of listening for incoming requests, and deciding whether to forward them on to the physical operation module according to the progress of any current jobs (or return stored output from said module).

# Integration

This is the next layer under the API for request handling. It keeps track of various aspects of device state, and dispatches threads for photography, the compute side of card recognition, physical card sorting/return and the ordering/sorting process, according to real-time input from the API layer.

# Device Operation

This element takes care of imaging and the physical handling of cards. The operation at a lower level is still a bit murky, and will heavily depend on the final mechanical design. In the meantime, testing at the integration layer will have to use a mocked implementation. The final design will heavily depend on how much of the work has to be outsourced to a separate controller, if any (factoring in available I/O, timing tolerances for the stepper motors etc.)

# Recognition

## Imaging

Once we have a picture of the card, we need to do a few more steps to identify the card. First, the image is cleaned up, optimized for OCR, and the desired text fields are cropped out. Next, we perform the OCR. We then try to identify the card based on the OCR output of each tested text field.

Ideally, we would be able to determine the orientation of the cards and identify upside-down cards as effectively as right-side-up cards. We should also be able to tag cards facing the wrong way. We might be able to use perceptual hashes for this last part (and maybe for recognizing set symbols).

At this time, recognition is the most computationally complex component of the overall sorting process. It will make heavy use of batch processing.

## Text Interpretation

The system currently uses a custom spell-checker designed to generate reasonable results even with badly-mangled input, since in my experience Tesseract can be unpredictable. It's designed to operate on short multi-word strings, such as card names.

It does this with substring matching. The idea is that strings with many matching substrings, and with a high sum of characters over those substrings, are more likely to be the correct match to a query string than strings that do not. Preferably, the order of these substrings would also matter, but this seems to massively increase the search space (becoming a partitioning/composition problem). The general approach is to take every string in our dictionary and collect all substrings, then match substrings from the mangled input to gauge the "similarity" of the mangled input to each dictionary word (by counting the letters in matching substrings belong to each dictionary string).

The complexity of the entire process is about O(n^3*m), where m is the number of possible strings and n is the maximum string length. The technique heavily depends on strings being short, and a separate technique should be used for blocks of text.

An extra wrinkle in this process is used to prevent the positions of the defects in the mangled string relative to the beginning and end of the string from strongly affecting the generated score. This is done by bringing the ends of the strings together and only then generating the substrings (using a circularly-linked list construct). This is necessary because without it, defects on either end only reduce the number of matching substrings by a tiny fraction as those closer to the middle.

Given the simplicity of the spell-checker, it's very surprising that the results are as consistent as they are. 

# Ordering

The “ordering” step determines what desired ordering is sent to the physical card sorting step. The final output of this step is simply a list of “sorting scores” in an order corresponding to the order of the cards in the input tray. This is forwarded to the actual sorting process to determine how best to generate that ordering.

The parameters to the ordering step are a list of cards (identified in a physical photography step which involves iterating through the entire input deck) and a “grouping chain” provided by the sort job console. This “grouping” chain tells you how cards should be grouped/ordered at each step in the chain. Groupings can be chained together in any order. For example, you could group cards alphabetically, then by rarity; you could group cards by rarity, then alphabetically; or you could group cards by set publication date, rarity, subtype. Furthermore, you can choose how cards are ordered within those groupings in terms of subgroups – e.g. the ordering common -> rare or rare -> common.
On server startup, we go through every supported grouping and map the list of all cards to the different subgroups within that group. When a sorting job comes in from an external source (an administration console), we map the subgroups to a subgroup ordering according to the sorting job’s parameters. Then, if we want to find the partial sorting score which comes from a particular grouping for a particular card, we read the card ID to subgroup map to get the subgroup, then punch that subgroup into the subgroup to partial sorting score map to get the input card’s sorting score.

This process is repeated for every desired sort grouping, in the grouping order described in the sort job command. After this process, each card is left with a list of partial sort scores. We then run a process to map the partial sort scores at each index to a number in a sequence from 1 to n, where n is the number of unique partial sort scores found in that index for all cards. The idea is to reduce the range of partial sort scores to the minimum possible, while retaining the orders of the partial sort scores at that index relative to each other. We do this for each index.

Once the partial sort scores have been reduced, we can then reduce the arrays of partial sort scores into single scores in the same way that we would reduce an array of digit characters representing a multi-digit number into that number, with the only difference being that each digit position uses a different base according to how many possible sort scores there are at that level. Once these final scores have been listed in order, we have our final ordering that we can send off to the sorting process.

# Sorting

## Physical Overview

The general geometry of the sorter is this: a trio of card trays, in which cards may only be added or removed individually from one end (in computer science terms, stacks), are connected together in such a way that only four card transfer operations are possible – a card can be removed from the top of the ‘main’ tray and put into the top of one of the two ‘sorting’ trays, or we can take a card from the top of one of the two ‘sorting’ trays and place it on the top of the ‘main’ tray. This device geometry was chosen since a physical stack-based fast quicksort can be accomplished using two trays for sorting, and one tray for card stack input/output and merging elements from the two sorting trays. The original concept for the system was queue-based, with card insertion and retrieval on different ends, but this fell out of favor for a number of practical reasons.

All tray sizes are the same in this design iteration.

Note that each circulation of all cards through the device requires 2n sorting operations – for each card, we need one operation to pull a card out of the input tray, and one operation to put one back in.

In the mechanical implementation currently under consideration, the decks inside the trays will be physically lifted and lowered to keep the tops of the decks at or above the top of the trays, to improve accessibility for the retrieval/insertion mechanisms.

With the current design, the height of the largest card stack we want to be able to sort at one time lower-bounds the height of the device. This is about 1'0" for the current target of about 1000 cards.

### Limitations

The sorting component, as it stands, has two major limitations – first, the machine can’t divide up the sorted deck into individual subdecks, and requires human assistance on that end. 

More importantly, the machine can only sort a limited number of cards at a time. A larger sort using the machine would require much more operator involvement than a smaller sort, and there are no plans at the moment for built-in support.

## Algorithmic Overview

At this time, physical sorting is done using a quicksort variant. A higher-complexity sort will generally require more circulations of the input deck through the system during the sorting process – as many as ceil(log2(n)), and as few as 1, where n is the number of cards in the deck. For example, a deck of 1024 cards will need as many as 10 circulations through the machine for a high-complexity sort, and as few as 1 for a simple binary sort.

### Sorting Algorithm Implementation

The speed of a quicksort is heavily dependent on the pivots we decide on from each sublist as we sort. Because the sort ordering is initially reduced to an unsorted sequence of numbers from 1 to m, we can easily choose pivots which bisect lists into sublists which contain roughly half as many sort score identifiers as the original list. This involves reading through sublists generated by the sort to find the median elements, which increases the time constant for the sort on the computational side, but has negligible impact on the physical sort time. In addition, we choose to consider lists fully sorted when the cardinality of the list is 1, regardless of how many copies of the element are present. This allows us to perform the sort in 2nlog2(2^ceil(log2m)) operations or less, where m is the number of unique cards from the perspective of the desired sort ordering – a huge savings over a naive merge sort method when there is a small number of card groupings, with a similar run time when all cards in the input deck are unique.

## Implementation

The sorting process is implemented as part of the sorter server. The sorting process is emulated step-by-step until a sort instruction list is generated (which should only take a fraction of a second). The elements of the sort instruction list are relayed one at a time to the mechanism controller. The sorter server waits for the controller to reply back with an “OK” message before sending the next instruction in the list, until the list of sorting instructions has been exhausted. On the controller side, each instruction is converted into a control signal/multiple control signals to the appropriate motor/motors (that is, the controller takes care of all the implementation details).

The sort can be interrupted if the server receives a ‘cancel’ or ‘pause’ HTTP request. In the event that such a command is received, the server takes stock of the cards in each tray, and either ceases to transmit instructions to the controller (‘pause’) or stops transmitting instructions to the controller before generating a new sequence of instructions to empty all cards into the output bin, then resuming transmission. 

Ideally there would also be provisions for stopping the controller from the server side mid-instruction (in the case of a stuck card or something of that nature). This would require the controller operations to be non-blocking.

The server can also respond to requests for updates from the administration console. It is through these requests that the operator is notified that a sort is paused, canceled (and how far into the cancellation process it is), in progress (and how far into the sort it is), completed, or that something has gone wrong and the system has shut itself down for servicing.