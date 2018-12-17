# Simple code to parse arguments

```scala
object TestMain {
  val ArgumentHelp =
    """
Arguments Help :
  --arg01 : Test Argument 01 (ex : asdf)
  --arg02 : Test Argument 02 (ex : zxcv)
""".stripMargin

  def main(args: Array[String]): Unit = {
    print("Arguments String : ")
    println(args.mkString(" "))

    if (args.length == 0) println(ArgumentHelp)

    val optionMap = args.sliding(2, 2).toList.map(option => option match {
      case Array("--arg01", arg01: String) => "arg01" -> arg01
      case Array("--arg02", arg02: String) => "arg02" -> arg02
      case Array(optionKey: String, optionValue: Any) => {
        println(s"Not Supported Option : $optionKey ($optionValue)")
        sys.exit(1)
      }
    }).toMap

    println("Parsed Option :")
    println(optionMap)
  }
}
```