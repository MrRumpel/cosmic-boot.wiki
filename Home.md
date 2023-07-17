db.collection.aggregate([
  {
    $addFields: {
      date: { $dateFromString: { dateString: "$dateString" } }
    }
  },
  {
    $match: {
      date: {
        $gte: new Date(startDateString),
        $lt: new Date(endDateString)
      },
      category: "electronics",
      price: { $gt: 100 }
    }
  },
  {
    $group: {
      _id: null, // Group all the documents into a single group
      count: { $sum: 1 } // Count the documents in the group
    }
  }
])