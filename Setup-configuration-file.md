- model: **Model Parameters**
  - model_type: Type of model - Options : ['sklearn', 'onnx']
  - model_path: Name of the model file Eg : 'horse_zebra.onnx'
  - model_file_type: Type of file extension Options : ['sklearn', 'onnx']
  - version: '1.0.0'
  - model_name: 'Give a name to your liking'
  - endpoint: Name of the API endpoint Eg. : 'predict'
  - protected: Allow Authentication - Options : [0: No authenticated, 1: Authenticated]
  - input_type: Data input type to API - Options : ['structured', 'serialized']
  - input_shape: Shape of the data - Eg. [224, 224, 3] , Only applicable if input_type : 'serialized'
  - server:
    - name: Name of the server - Eg. 'autodeploy'
    - port: API Port - Eg. 8000

- input_schema: Change based on if input_type is serialzed or structured. Eg. below is for serialized, for structured refer [example](dfsfsd)
  - input: 'string'
out_schema:
        out: 'int'
        probablity: 'float'
        status: 'int'
dependency:
        path: '/app/model_dependencies'
monitor:
        server:
                name: 'rabbitmq'
                port: 5672
        data_drift:
                name: 'KSDrift'
                reference_data: 'structured_ref.npy'
                type: 'info'
        custom_metric:
                path: 'custom'
        metrics:
                average_per_day:
                        type: 'info'
