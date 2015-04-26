SF2. Полезное

Для того чтобы убрать "/faces" из URL, нужно прописать в web.xml следующее:    <url-pattern>*. faces</url-pattern>

Логи glassfish лежат в "glassfish/domains/domain1/logs/server.log". Для генерации логов переменной можно добавить System.out.println().

prependId - идентификатор автоматически добавляемый к форме при ее генерации.

Рекомендуется использовать CDI бины (@Named) вместо @ManagedBean. Для их активизации необходимо создать пустой файл beans.xml в директории WEB-INF.

Рекомендуется делать управляемые бины Serializable. Для CDI бинов с охватом сеанса это требование обязательно.

Геттер должен присутствовать всегда в бине, даже если он не нужен.

Для связывания вспомогательного бина с основным используется атрибут "binding".

Для встраивания свойства CDI бина необходимо написать @Inject private UserBean currentUser;

Для создания списка сообщений необходимо создать файл "messages.properties" в папке с java классами. Для объявления связки с этим файлом нужно добавить в файл faces-config.xml в тег <application> следующее <resourse-bundle><base-name>com.corejsf.messages</base-name><var>msgs</var></resourse-bundle>., Для вставки переменной, следует использовать запись такого вида currentScore=Your current score is {0} в файле сообщений, и <h:outputFormat value="#{msgs.currentScore}"><f:param value="#{quizBean.Score}"/></h:outputFormat>. Для более подробного описания формата смотреть класс MessageFormat.

У бинов CDI имеется дополнительная область просмотра @ConversationScoped - область диалога. Для ее добавления нужно

добавить переменную экземпляра private @Inject Conversation conversation. Она будет автоматически инициализирована вместе с объектом Conversation при создании бина.

Вызвать метод conversation.begin(), чтобы перевести бин из области запроса в область диалога.

Вызвать метод converrsation.end(), чтобы удалить бин из области диалога


Анатации @PostConstruct и @PreDestroy - для определения метода бина сразу после создания и перед выходом из области действия соответственно.

Для REST применяется кнопка <button> использующая метод GET и outcome вычисляется до подготовки страницы к отображению, в то время как <commandButton> делает запрос POST и action вычисляется после нажатия кнопки.

Для REST для формирования удобочитаемого вида URL необходимо добавить в HEAD <f:metadata><f:viewParam name="item" value="#{catalog.currentItem}"/></f:metadata>.

Для обращения из бина к компоненту страницы по ее id можно использовать следующее UIComponent component = event.getComponent().findComponent("name"). Они должны находиться в одной и той же форме.

В компонент <f:selectItem> можно передавать объект типа javax.faces.model.SelectItem. И вообще все используемые модели можно найти в пакете javax.faces.model.

Для вывода сообщений следует использовать <h:messages> и <h:message>(отображает только сообщение для конкретного компонента, указанного в "for").

Пример подключения к БД 
public class CustomerBean {
        @Resource(name = "jdbc/mydb")
 private DataSource ds;
 public ResultSet getAll() throws SQLException {
  Connection conn = ds.getConnection();
  try {
   Statement stmt = conn.createStatement();
   ResultSet result = stmt.executeQuery("SELECT * FROM Customers");
                        //return ResultSupport.toResult(result);
   CachedRowSet crs = new com.sun.rowset.CachedRowSetImpl();
                        // или использовать реализацию от поставщика БД
   crs.populate(result);
   return crs;
  } finally {
   conn.close();
  }
 }
}


Пример обновления формы на странице без использования JS. Для CommandButton и commandLink передают запросы автоматически и нет необходимости использовать атрибут "onchange"
 valueChangeListener="#{form.countryChanged}">
       itemLabel="#{loc.displayCountry}" itemValue="#{loc.country}"/>


public void countryChanged(ValueChangeEvent event) {
  for (Locale loc : countries)
     if (loc.getCountry().equals(event.getNewValue()))
        FacesContext.getCurrentInctance().getViewRoot.setLocale(loc);


Существует 2 варианта закрепления прослушивателя за компонентами: атрибут valueChangeListener и тег <f:valueChangeListener>. 2-ой позволяет добавлять несколько прослушивателей к компоненту.

valueChangeListener="#{form.countryChanged}">
или
 <f:valueChangeListener type="com.corejsf.CountryListener"/> //нужно указывать класс листенера


Если указан <f:valueChangeListener>, то классы прослушиватели java должны реализовывать интерфейс ActionListener, который определяет метод ProcessAction.
public class CountryListener implements ValueChangeListener {
 public void processValueChange(ValueChangeEvent event) {
  FacesContect context = FacesContext.getCurrentInstance();
  if ("US".equals(event.getNewValue()))
    context.getVieewRoot().setLocale(Locale.US);
  else
    context.getViewRoot().setLocale(Locale.CANADA);
 }
}


Для исключения проверки обяхательных полей (или других проверок), после onchange события, следует добавить атрибут immediate= "true" такого компонента, а в методе класса добавить строку context.renderResponse(); который приводит к пропуску последней части жизненого цикла, включая проверку правильности остальных компонентов ввода в форме, вплоть до фазы подготовки ответа к отображению. Для командных компонентов (cammandButon и commandLink) необходимо только добавить immediate= "true", без context.renderResponse(); в java классе.

Для проверки группы компонентов (например панель) можно использовать следующее:
 Public void ValidateDate(ComponentSystemEvent event) {
  UIComponent source = event.getComponent();
  UIInput dayInput = (UIInput) source.findComponent("day");
  

UIInput monthInput = (UIInput) source.findComponent("month");
 UIInput yearInput = (UIInput) source.findComponent("year");
 int d = ((Integer) dayInput.getLocalValue()).intValue;
  int m = ((Integer) monthInput.getLocalValue()).intValue;
 int y = ((Integer) yearInput.getLocalValue()).intValue;
  if (!isValiDate(d, m, y)) {
    FacesMessage message = com.corejsf.util.Messages.getMessage("com.corejsf.messages", "invalideDate", null);
    message.setSeverity(FacesMessage;.SEVERITY_ERROR);
    FacesContext context = FacesContext.getCurrentInsance();
    context.addMessage(source.getClientId(), message);
    context.renderResponce();
  }

}

Для проверки залогинился ли клиент в системе и в зависимости от этого отображать ему контент или отправить на страницу входа:
 <f:view>
  <f:event type="preRenderView" listener="#{user.checkLogin}"/>
    <h:head>
    ....
    <h:body>
    .....
 </f:view>

в классе листенера

  public void checkLogin(ComponentSystemEvent event) {
    if (!loggedIn) {
      FacesContext context = FacesContext.getCurrentInstance();
      ConfigurableNavigationHandler handler = (ConfigurableNavigationGandler) context.getApplication().getNavigationHadler();
      handler.performNavigation("login");
    }
  }


