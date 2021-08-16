from flask import Flask, jsonify, request
from flask_restx import Api, Resource

app = Flask(__name__)
api = Api(app)

@api.route('/hosp/<string:keyword1>', methods = ['GET'])
class GetKeywordOne(Resource):
    def get(self, keyword1):
        data = '[One] '
        data += keyword1
        # return jsonify(data)
        return data
    
    def post(self):
        pass # 구현 X

@api.route('/hosp/<string:keyword1>/<string:keyword2>', methods = ['GET'])
class GetKeywordTwo(Resource):
    def get(self, keyword1, keyword2):
        data = '[Two] '
        data += keyword1 + ', ' 
        data += keyword2
        # return jsonify(data)
        return data
    
    def post(self):
        pass # 구현 X

if __name__ == "__main__":
    app.run(debug=True, host="0.0.0.0", port=80)