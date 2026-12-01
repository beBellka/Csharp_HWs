№1 А
Метод должен иметь два параметра типа int и возвращать void
void OnScoreChangedHandler(int oldScore, int newScore)

№1 В
?.Invoke() проверяет, не равен ли делегат null, перед вызовом
Если убрать ? и никто не подписан на делегат, произойдёт NullReferenceException

№1 С
Проблема в том, что любой внешний код может вызвать делегат или изменить список подписчиков
Нужно ичпользовать ключевое слово event. Оно позволит внешниму коду только подписываться и отписываться

№2
public Action<string> NotifyPlayer;

public Func<int, float, int> CalculateDamage;

public Predicate<Enemy> IsEnemyAlive;

Action<string> - не возвращает значение
Func<int, float, int> - принимает два аргумента и возвращает int
Predicate<Enemy> - принимает Enemy и возвращает bool

№3 А
Лог: подобран Меч
Звук: подобрание Меч

№3 В
Переменначя onItemPicked станет равна null, тк все методы отписаны

№3 С
Да, если сохранить ссылку на лямбду. Если лямбда не сохранена, отписаться от неё напрямую нельзя
