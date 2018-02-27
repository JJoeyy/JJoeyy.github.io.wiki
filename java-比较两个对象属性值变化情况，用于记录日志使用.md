转自 -->http://blog.csdn.net/I__Rookie/article/details/52604899<br>
//俩个javabean 新老的对比
```
private String contrastObj(Object oldBean, Object newBean) {
        String str="";
        //if (oldBean instanceof SysConfServer && newBean instanceof SysConfServer) {
        try {

                Class clazz = oldBean.getClass();
                Field[] fields = oldBean.getClass().getDeclaredFields();
                int i=1;
                for (Field field : fields) {
                    if("serialVersionUID".equals(field.getName())){
                        continue;
                    }
                    PropertyDescriptor pd = new PropertyDescriptor(field.getName(), clazz);
                    Method getMethod = pd.getReadMethod();
                    Object o1 = getMethod.invoke(oldBean);
                    Object o2 = getMethod.invoke(newBean);
                    if(o1==null || o2 == null){
                        continue;
                    }
                    if (!o1.toString().equals(o2.toString())) {
                        if(i!=1){
                            str+=";";
                        }
                        str+=i+"、字段名称"+field.getName()+",旧值:"+o1+",新值:"+o2;
                        i++;
                    }


            }

        } catch (Exception e) {
            e.printStackTrace();
        }
        if("".equals(str)){
            str = "无修改";
        }

        return str;
    }
```