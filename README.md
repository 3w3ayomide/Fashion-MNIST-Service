# Fashion MNIST as a Service on Docker

This project implements a machine learning platform for the Fashion MNIST dataset using Docker container technologies. It consists of four different Docker containers (MLflow, Jupyter Notebook, PostgreSQL, and TensorBoard) that are configured in the `docker-compose.yml` file.

## Project Structure

```
.
├── .gitignore
├── app
│   ├── fmnist
│   │   ├── __init__.py
│   │   ├── fmnistexperiment.py
│   │   └── utils.py
│   ├── main.py
│   └── model_train_test.ipynb
├── artifacts
│   ├── 1
│   │   └── cfc82224b9e843b39504bbd50dbe059e
│   │       ├── artifacts
│   │       │   ├── model
│   │       │   │   ├── MLmodel
│   │       │   │   └── conda.yaml
│   │       │   │   ├── data
│   │       │   │   │   ├── keras_module.txt
│   │       │   │   │   └── model.h5
│   │       │   └── models
│   │       │       ├── MLmodel
│   │       │       ├── conda.yaml
│   │       │       └── data
│   │       │           ├── keras_module.txt
│   │       │           └── model.h5
│   └── data
│       └── add_csv_files_here
├── docker-compose.yml
├── docs
│   ├── image_mf_01.png
│   ├── image_mf_02.png
│   ├── image_mf_03.png
│   ├── image_mf_04.png
│   ├── image_mf_05.png
│   ├── image_nb_00.png
│   ├── image_tb_01.png
│   ├── image_tb_02.png
│   ├── image_tb_03.png
│   └── image_tb_04.png
└── logs
    └── tensorboard
        └── images
            └── cm
                └── 20190902-161654
                    ├── events.out.tfevents.1567441049.a90546e13c09
                    ├── events.out.tfevents.1567441110.a90546e13c09
                    ├── events.out.tfevents.1567441146.a90546e13c09
                    ├── events.out.tfevents.1567441178.a90546e13c09
                    ├── events.out.tfevents.1567441211.a90546e13c09
                    ├── events.out.tfevents.1567441245.a90546e13c09
                    ├── events.out.tfevents.1567441293.a90546e13c09
                    ├── events.out.tfevents.1567441332.a90546e13c09
                    ├── events.out.tfevents.1567441366.a90546e13c09
                    └── events.out.tfevents.1567441401.a90546e13c09
```

## Setup and Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Build and run the Docker containers:**
   ```bash
   docker-compose up --build
   ```

3. **Access the services:**
   - MLflow: `http://localhost:5000`
   - Jupyter Notebook: `http://localhost:8888`
   - PostgreSQL: Connect using your preferred database client.
   - TensorBoard: `http://localhost:6006`

## Usage

- Add your CSV files to the `data/add_csv_files_here` directory.
- Use the Jupyter Notebook (`model_train_test.ipynb`) to train and test your model.
- Monitor training metrics in TensorBoard.
- Track your experiments with MLflow.

## Requirements

For the complete list of dependencies, refer to the `requirements.txt` file.
