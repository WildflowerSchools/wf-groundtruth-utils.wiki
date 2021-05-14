# Experiment 1

    dotenv groundtruth create-job -p labelbox -d ckb1bsuum2smq0753e3vr0cd6 -o ./ignore/ontologies/coco_pose_ontology_elbows_and_wrists.json "Keypoint Experiment 1 - Elbows & Wrists"
    dotenv groundtruth create-job -p labelbox -d ckb1bsuum2smq0753e3vr0cd6 -o ./ignore/ontologies/coco_pose_ontology_elbows.json "Keypoint Experiment 1 - Elbows Only"
    dotenv groundtruth create-job -p labelbox -d ckb1bsuum2smq0753e3vr0cd6 -o ./ignore/ontologies/coco_pose_ontology_wrists.json "Keypoint Experiment 1 - Wrists Only"

# Experiment 2

### Regenerate a new keypoint dataset
    groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/workflow-test-with-bounding-boxes-for-labelbox-05082020 > ./ignore/Workflow\ Test\ Images\ 1

### Shuffle.py
```
import json
import random
import sys

with open(sys.argv[1], 'r') as j:
    d = json.load(j)

limit = int(sys.argv[2])

random.shuffle(d)

d = d[:limit]

print(json.dumps(d))
```

    python ./ignore/shuffle.py ./ignore/Workflow\ Test\ Images\ 1 75 > ./ignore/Playbook\ Experiments\ -\ Keypoint\ Images\ 75\ - 06-09-2020.json

    dotenv groundtruth create-job -p labelbox -d ckb819u1n1g7907010lbc7urh -o ./ignore/ontologies/coco_pose_ontology_elbow_and_wrists_ordered_by_side.json "Keypoint Experiment 2 - OrderBy Side of Body"
    
# Experiment 4

    python ./ignore/shuffle.py ./ignore/Workflow\ Test\ Images\ 1 50 > ./ignore/Playbook\ Experiments\ -\ Keypoint\ Images\ 50\ -\ 06-09-2020.json
    
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex4_nose_and_neck.json "Keypoint Experiment 4 - Nose/Neck"
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex4_eyes_and_ears.json "Keypoint Experiment 4 - Eyes/Ears"
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex4_shoulders_and_hips.json "Keypoint Experiment 4 - Shoulders/Hips"
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex4_knees_and_ankles.json "Keypoint Experiment 4 - Knees/Ankles"

# Experiment 5

    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex5_face.json "Keypoint Experiment 5 - Face"
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex5_upper_body.json "Keypoint Experiment 5 - Upper Body"
    dotenv groundtruth create-job -p labelbox -d ckb8fgtmenp230751s7vw9f8i -o ./ignore/ontologies/coco_pose_ontology_ex5_lower_body.json "Keypoint Experiment 5 - Lower Body"

# Experiment 6

    python ./ignore/shuffle.py ./ignore/Workflow\ Test\ Images\ 1 50 > ./ignore/Playbook\ Experiments\ -\ Keypoint\ Images\ 50\ -\ Set\ 1\ -\ 06-16-2020.json
    python ./ignore/shuffle.py ./ignore/Workflow\ Test\ Images\ 1 50 > ./ignore/Playbook\ Experiments\ -\ Keypoint\ Images\ 50\ -\ Set\ 2\ -\ 06-16-2020.json
    
    dotenv groundtruth create-job -p labelbox -d ckbi6c4n1e9ra0740kxtyda45 -o ./ignore/ontologies/coco_pose_ontology_ex6_searchable_keypoints.json "Keypoint Experiment 6 - Full (training)"
    dotenv groundtruth create-job -p labelbox -d ckbi6cgcpvs0w0a4247tcfs71 -o ./ignore/ontologies/coco_pose_ontology_ex6_searchable_keypoints.json "Keypoint Experiment 6 - Full (test)"

# MAL Test
    
    dotenv groundtruth create-job -p labelbox -d ckah3qtwe960c0712zye9t2rb -o ./ignore/ontologies/coco_pose_ontology_mal_test.json Test-Model-Assisted-Labeling
    
    
    dotenv groundtruth create-job -p labelbox -d ckah3qtwe960c0712zye9t2rb -o ./ignore/ontologies/coco_pose_ontology_mal_test.json Test-Model-Assisted-Labeling-2
    
    dotenv groundtruth delete-mals -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal -m ./output/mal/labelbox-mal-06-22-2020T16:32:42.ndjson Test-Model-Assisted-Labeling-2
    
    dotenv groundtruth create-job -p labelbox -d ckbr6p7io5gj307803nxm4wzz acoco_pose_ontology_test_single_person.json Test-Single-Person
    
    dotenv groundtruth upload-mal-ndjson -m ./output/mal/labelbox-mal-delete-single-image.ndjson Test-Single-Person
    
# Experiment 7

    dotenv groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/capucine-training-images/ > ./ignore/annotations/Capucine\ Images
    python ./ignore/shuffle.py ./ignore/annotations/Capucine\ Images 50 > ./ignore/Playbook\ Experiments\ -\ EX7\ -\ Bounding\ Box\ Images\ 50\ -\ No\ Annotations.json

    dotenv groundtruth create-job -p labelbox -d ckbrbmzvd17020799lbkbroic -o ./ignore/ontologies/coco_pose_ontology_ex7_boxes.json "Keypoint Experiment 7 - Boxes Pre-Annotated"
    dotenv groundtruth create-job -p labelbox -d ckbrbni4a8osv07627xn69xu0 -o ./ignore/ontologies/coco_pose_ontology_ex7_boxes.json "Keypoint Experiment 7 - Boxes No Annotations"
    
    dotenv groundtruth generate-mal-ndjson -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal "Keypoint Experiment 7 - Boxes Pre-Annotated"
    dotenv groundtruth upload-mal-ndjson -m ./output/mal/labelbox-mal-06-22-2020T22:39:45.ndjson "Keypoint Experiment 7 - Boxes Pre-Annotated"
    dotenv groundtruth status-mal-ndjson -i 0y5akzqut6g1B9TkbGCftlQvpDagQskW "Keypoint Experiment 7 - Boxes Pre-Annotated"
    
# Experiment 8

    dotenv groundtruth create-job -p labelbox -d ckbrbmzvd17020799lbkbroic -o ./ignore/ontologies/coco_pose_ontology_ex8_boxes.json "Keypoint Experiment 8 - Boxes Pre-Annotated - Yolov4"
    
    dotenv groundtruth generate-mal-ndjson -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal "Keypoint Experiment 8 - Boxes Pre-Annotated - Yolov4"
    dotenv groundtruth upload-mal-ndjson -m ./output/mal/labelbox-mal-06-24-2020T19:59:38.ndjson "Keypoint Experiment 8 - Boxes Pre-Annotated - Yolov4"
    dotenv groundtruth status-mal-ndjson -i tX5Kvqi59WssNSU0NsP8Ou1UOOiN6fCu "Keypoint Experiment 8 - Boxes Pre-Annotated - Yolov4"
    
# Experiment 9

    dotenv groundtruth generate-image-set -p labelbox -m separate --naked "Keypoint Experiment 7 - Boxes No Annotations"
    
    dotenv groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/experiment-9-images-for-keypoint-labeling/ > ./ignore/annotations/Experiment\ 9\ for\ Keypoint\ Labeling.json
    
    dotenv groundtruth create-job -p labelbox -d ckbx6dysf5a3d0794m3pn801f -o ./ignore/ontologies/coco_pose_ontology_ex9_all_keypoints_with_labeled_boxes.json "Keypoint Experiment 9 - All Keypoints With Labeled Boxes"
    
    dotenv groundtruth generate-coco -p labelbox -m separate ./ignore/generate_coco_configs/generate_coco_config_bounding_boxes.yml
    
    dotenv groundtruth generate-mal-ndjson -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal -c /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/coco-06-27-2020T02:12:10.json "Keypoint Experiment 9 - All Keypoints With Labeled Boxes"
    dotenv groundtruth upload-mal-ndjson -m ./output/mal/labelbox-mal-06-27-2020T02:40:24.ndjson "Keypoint Experiment 9 - All Keypoints With Labeled Boxes"
    dotenv groundtruth status-mal-ndjson -i kRzidiTcm8pfenDNoayTeXcXf4IW9acF "Keypoint Experiment 9 - All Keypoints With Labeled Boxes"
    
# Official Capucine Box Labeling Job

    dotenv groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/capucine-training-images/ > ./ignore/annotations/Capucine\ Images
    
    dotenv groundtruth create-job -p labelbox -d ckc4zt2f001p70721s8zm6gft -o ./ignore/ontologies/coco_pose_ontology_official_capucine_bbox.json "Capucine - Bounding Boxes"
    
# Official Capucine Keypoint Generation

    dotenv groundtruth generate-image-set -p labelbox --naked --mode separate -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output --filter-min-confidence .85 --filter-min-labelers 3 "Capucine - Bounding Boxes"
    
    dotenv groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/capucine-training-images-for-keypoint-labeling  > ./ignore/annotations/Capucine\ -\ Raw\ Images\ for\ Keypoint\ Labeling.json
    
    dotenv groundtruth create-job -p labelbox -d ckcgtdnbkutrv07499ude67z6 -o ./ignore/ontologies/coco_pose_ontology_official_capucine_keypoint.json "Capucine - Keypoints"
    
    dotenv groundtruth generate-coco -p labelbox -m separate ./ignore/generate_coco_configs/generate_coco_config_capucine_bboxes.yml
    
    dotenv groundtruth generate-mal-ndjson -o /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal -c /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/coco-07-10-2020T18:02:17.json "Capucine - Keypoints"
    
    dotenv groundtruth upload-mal-ndjson -m /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal/labelbox-mal-07-10-2020T18:03:26.ndjson "Capucine - Keypoints"
    
    dotenv groundtruth status-mal-ndjson -i yhxYaiQBpVNBUqgOgTzkRTLOqELb6wJa "Capucine - Keypoints"

#Append Official Capucine Job

    dotenv groundtruth generate-image-set -p labelbox --naked --mode separate --append "Capucine - Keypoints" --filter-min-confidence .80 --filter-min-labelers 3 "Capucine - Bounding Boxes"
    
    # Upload images to s3://wf-sagemaker-us-east-2/datasets/capucine-training-images-for-keypoint-labeling-append-07-20-2020
    
    dotenv groundtruth generate-manifest -p labelbox s3://wf-sagemaker-us-east-2/datasets/capucine-training-images-for-keypoint-labeling-append-08-13-2020  > ./ignore/annotations/Capucine\ -\ Raw\ Images\ for\ Keypoint\ Labeling\ Append\ 08-13-2020.json
    
    dotenv groundtruth create-dataset --manifest ./ignore/annotations/Capucine\ -\ Raw\ Images\ for\ Keypoint\ Labeling\ Append\ 08-13-2020.json "Capucine - Raw Images for Keypoint Labeling - 08-13-2020"
    
    # Dataset ID: ckdu83ciu90lx0791fy79b5jm
    
    dotenv groundtruth generate-coco -p labelbox --output ./output/coco-datasets/coco-append-capucine-keypoint-labeling_bounding-boxes-only -m separate --filter-min-confidence .80 --filter-min-labelers 3 ./ignore/generate_coco_configs/generate_coco_config_capucine_bboxes.yml
    
    # Coco File: ./output/coco-datasets/coco-append-capucine-keypoint-labeling_bounding-boxes-only/coco-08-14-2020T07:46:33.json
    
    # Link the Dataset to the Project
    
    dotenv groundtruth generate-mal-ndjson --dataset-id ckdu83ciu90lx0791fy79b5jm -o ./output/mal --coco-json ./output/coco-datasets/coco-append-capucine-keypoint-labeling_bounding-boxes-only/coco-08-14-2020T07:46:33.json "Capucine - Keypoints"
    
    # Created MAL file: ./output/mal/labelbox-mal-07-20-2020T17:43:36.ndjson
    
    dotenv groundtruth upload-mal-ndjson -m ./output/mal/labelbox-mal-08-14-2020T07:53:32.ndjson "Capucine - Keypoints"
        
    # lI5HC9HPQFepepiW4OAxW5USEmDC2gMQ
    
    dotenv groundtruth status-mal-ndjson -i lI5HC9HPQFepepiW4OAxW5USEmDC2gMQ "Capucine - Keypoints"

#Official Keypoint Training Job

    python ./ignore/shuffle.py ./ignore/annotations/Capucine\ -\ Raw\ Images\ for\ Keypoint\ Labeling.json 75 > ./ignore/annotations/Training\ Keypoints.json
    
    # Upload annotation file to Labelbox - Dataset ID = ckcl38puierg40767a23869o8
    
    dotenv groundtruth create-job -p labelbox -d ckcl38puierg40767a23869o8 -o ./ignore/ontologies/coco_pose_ontology_official_capucine_keypoint.json "Training - Keypoints"
    
    # Project ID = ckcl3fbtjv6f4074940jox2lr
    
    dotenv groundtruth generate-mal-ndjson -o ./output/mal -c ./output/coco-07-10-2020T18:02:17.json "Training - Keypoints"
    
    dotenv groundtruth upload-mal-ndjson -m /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/output/mal/labelbox-mal-07-13-2020T17:44:49.ndjson "Training - Keypoints"
    
    dotenv groundtruth status-mal-ndjson -i mhjeAcIm0gaM7YsgcNlkvXWo2IpLXuFn "Training - Keypoints"
    
#Official Alphapose Training Data

    dotenv groundtruth generate-coco -p labelbox -m combine --filter-min-labelers 2 --validation-set 0.3  --coco-file-name wf-train.json --validation-file-name wf-val.json /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/ignore/generate_coco_configs/generate_coco_config_capucine_training_data.yml
    tar -czvf wf-coco-gt-alphapose-v{VERSION}.tar.gz -C wf-coco-gt-alphapose-v{VERSION} .
    
#Official YOLO Training data

    dotenv groundtruth generate-coco -p labelbox -m combine --filter-min-labelers 3 --validation-set 0.3 --coco-file-name wf-train.json --validation-file-name wf-val.json /Users/btalberg/Projects/WildFlower/wf-groundtruth-utils/ignore/generate_coco_configs/generate_coco_config_capucine_bboxes_training_data.yml
    
    # Use output to create a folder structure like:
    # |-> images/
    # |-> wf-train.json
    # |-> wf-val.json 
    
    # Copy into the wf-coco-to-yolo project into a data folder 
    
    # wf-coco-to-yolo project
    ./convert.sh
    tar -czvf wf-yolo-gt-darknet-v0.2.tar.gz -C output wf