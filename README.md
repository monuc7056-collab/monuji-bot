export default function handler(req, res) {

  const database = {
    "8090130045": {
      name: "Amit Kumar",
      city: "Delhi",
      operator: "Jio",
      email: "amit.fake@gmail.com"
    },
    "9876543210": {
      name: "Rohit Singh",
      city: "Mumbai",
      operator: "Airtel",
      email: "rohit.fake@gmail.com"
    }
  };

  const num = req.query.num;

  if (!num) {
    return res.json({
      success: false,
      error: "Number not provided"
    });
  }

  if (database[num]) {
    return res.json({
      success: true,
      number: num,
      data: database[num]
    });
  } else {
    return res.json({
      success: false,
      error: "Number not found"
    });
  }
}
