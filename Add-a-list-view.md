A list view is a view with a form, a search button and a grid.

As soon as you click the search button a call to the method rpc() of the list view is done and, as soon as the result is available, it is shown inside a grid.

In order to create a list view we must extend the class AbstractView and fill some methods:

```java

package com.sample.helloWorld;

import com.google.common.collect.Lists;
import io.mateu.ui.core.client.components.fields.grids.columns.AbstractColumn;
import io.mateu.ui.core.client.components.fields.grids.columns.OutputColumn;
import io.mateu.ui.core.client.views.AbstractListView;
import io.mateu.ui.core.shared.AsyncCallback;
import io.mateu.ui.core.shared.Data;

import java.util.List;

/**
 * Created by miguel on 10/6/17.
 */
public class MyFirstListView extends AbstractListView {

    @Override
    public String getTitle() {
        return "My first list view";
    }

    @Override
    public void build() {
        
    }

    @Override
    public List<AbstractColumn> createColumns() {
        return Lists.newArrayList(
                new OutputColumn("name", "Name", 100)
                , new OutputColumn("surname", "Surname", 100)
        );
    }

    @Override
    public void rpc(Data parameters, AsyncCallback<Data> asyncCallback) {
        Data data = new Data();
        data.getList("_data").add(new Data("name", "Mateu", "surname", "Pérez"));
        data.getList("_data").add(new Data("name", "Antònia", "surname", "Galmés"));
        data.getList("_data").add(new Data("name", "Miguel", "surname", "Pérez"));

        asyncCallback.onSuccess(data);
    }

}


```

> por defecto coger el nº de registros del resultado, y el nº de páginas será 1

This will be the result: 


![My first list view](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox7.png?raw=true)

Please note that the callback passed to the rpc() method expects a Data object. Data shown in the list view correspond to the _data entry of that Data object, and that columns ids must match the attributes of each row Data object.  

Usually that data will come from a sql query, the contents of a file or a call to a web service.

By default the search starts as soon as the list view is opened. You can change this behaviour by overriding the method isSearchOnOpen()

```java
    @Override
    public boolean isSearchOnOpen() {
        return false;
    }
```

## SQL list view

To use the SqlListView provided by mateu-ui you must first provide a ServerApp class.

To do it you must first create a class that extends the BaseServerSideApp class:

```java
package com.sample.helloWorld;

import io.mateu.ui.core.server.BaseServerSideApp;
import io.mateu.ui.core.shared.FileLocator;
import io.mateu.ui.core.shared.UserData;

import javax.sql.DataSource;

/**
 * Created by miguel on 10/6/17.
 */
public class MyServerSideApp extends BaseServerSideApp {
    public DataSource getJdbcDataSource() throws Throwable {
        return null;
    }


    @Override
    public UserData authenticate(String login, String password) throws Exception {
        return null;
    }

    @Override
    public void changePassword(String login, String oldPassword, String newPassword) throws Exception {
        
    }

    @Override
    public void updateProfile(String login, String name, String email, FileLocator foto) throws Exception {

    }

    @Override
    public void updateFoto(String login, FileLocator foto) {

    }
}
```

Then you must add a META-INF/services/io.mateu.ui.ServerSideApp file to your project pointing to your ServerApp class.

    com.sample.helloWorld.MyServerSideApp 


At this moment our main concern is the method getJdbcDataSource(). You must fill it in order to make the SQLListView work.

You can do it any way you like (creating the datasource by yourself, by jndi, spring, guice, CDi, ...).

> considerar utilizar uno de ellos por defecto

Example:

```java

...

import org.hsqldb.jdbc.JDBCDataSource;

...

    private static JDBCDataSource jdbcDataSource;

    public DataSource getJdbcDataSource() throws Throwable {
        if (jdbcDataSource == null) {
            System.out.println("Creating datasource");
            jdbcDataSource = new JDBCDataSource();
            jdbcDataSource.setDatabaseName("mem:.");
            jdbcDataSource.setUser("SA");
            jdbcDataSource.setPassword("");

            System.out.println("Datasource available");
        }
        return jdbcDataSource;
    }

```

Now we can create our SQLListView:

```java
package com.sample.helloWorld;

import io.mateu.ui.core.client.app.MateuUI;
import io.mateu.ui.core.client.components.fields.TextField;
import io.mateu.ui.core.client.components.fields.grids.columns.AbstractColumn;
import io.mateu.ui.core.client.components.fields.grids.columns.OutputColumn;
import io.mateu.ui.core.client.views.AbstractEditorView;
import io.mateu.ui.core.client.views.AbstractSqlListView;
import io.mateu.ui.core.client.views.BaseEditorView;
import io.mateu.ui.core.shared.AsyncCallback;
import io.mateu.ui.core.shared.Data;

import java.util.Arrays;
import java.util.List;

/**
 * Created by miguel on 10/6/17.
 */
public class MyFirstSQLListView extends AbstractSqlListView {

    @Override
    public String getSql() {
        String sql = "select id,codetime,address, beat , crimedescr from crimes " +
                "where id = id ";
        if (!getData().isEmpty("fn")) {
            sql += " and lower(address) like '%" +
                    getData().getString("fn")
                            .toLowerCase().replaceAll("'", "''") + "%'";
        }
        if (!getData().isEmpty("ln")) {
            sql += " and lower(crimedescr) like '%" +
                    getData().getString("ln")
                            .toLowerCase().replaceAll("'", "''") + "%'";
        }
        sql += " order by id";
        return sql;
    }

    @Override
    public List<AbstractColumn> createColumns() {
        return Arrays.asList(
                new OutputColumn("col1", "Code time", 100)
                , new OutputColumn("col2", "Address", 200)
                , new OutputColumn("col3", "Beat", 50)
                , new OutputColumn("col4", "Crime descr.", 200)
        );
    }

    @Override
    public String getTitle() {
        return "My first sql list view";
    }

    @Override
    public void build() {
        add(new TextField("fn", "Address").setRequired(true))
                .add(new TextField("ln", "Crime description"))
        ;
    }

}


```
