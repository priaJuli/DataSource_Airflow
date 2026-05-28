mongosh mongodb://airflow:airflow@localhost:27017

db.raw_transactions.aggregate([
  { $group: { _id: "$ownership" } }, // Groups by the field to get unique values
  { $sort: { _id: 1 } }                  // 1 for Ascending, -1 for Descending
])

db.raw_transactions.aggregate([{
        "$match": {
            "region": "East",
            "year": {"$gte": 2024}
        }
    },
    {
        "$group": {
            "_id": "$ownership",
            "total_hospitals": {"$sum": 1},  
            "total_patient_volume": {"$sum": "$patient_volume"}
        }
    },
    {
        "$sort": {"total_hospitals": -1}
    }]);