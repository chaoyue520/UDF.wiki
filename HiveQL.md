Python实现UDF后如何在HiveQL中使用呢？可以通过 `TRANSFORM...AS` 在 HiveQL 中使用

      SELECT TRANSFORM (<columns>)
      USING 'python <python_script>'
      AS (<columns>)
      FROM <table>;

其中， SELECT 中的 columns 是 FROM 中 table 的列名， 而 AS 中的 columns 是经过 USING 中 Python 脚本 python_script 计算返回的列名。