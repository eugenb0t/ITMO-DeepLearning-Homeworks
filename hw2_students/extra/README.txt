Supplementary manual-review annotations for HW2 bonus 6.1

50 additional images (25 cat, 25 dog) were selected from the official Oxford-IIIT Pet test image list, which has no XML head-box annotations. They are disjoint from the original train/validation/test split. YOLO26n fine-tuned on the original train split supplied candidate boxes; each candidate was visually inspected at full resolution, class checked against the breed name, and accepted only when its box tightly covered the animal head ROI. The inspection took approximately 8 minutes; ambiguous/cropped views were excluded during candidate selection. Coordinates in labels/*.txt are normalized YOLO class/cx/cy/w/h; annotations.csv preserves pixel xyxy and source filenames.

Source: https://www.robots.ox.ac.uk/~vgg/data/pets/ . Dataset license: CC BY-SA 4.0; photographs retain original owners' copyright.
