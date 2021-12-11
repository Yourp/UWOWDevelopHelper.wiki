# Генерация шаблонов скриптов

Перед первой генерацией необходимо [настроить](https://github.com/Yourp/UWOWDevelopHelper/wiki/Settings) программу!

## Выбираем класс персонажа

Для примера выберем Жреца:

![](Img/ClassSelected.jpg)

## Выбираем тип скрипта

Какой скрипт нам нужен? `AuraScript` или `SpellScript`? Для примера возьмем `AuraScript`.

![](Img/ScriptSelected.jpg)

## Заполнение строки "Spells IDs"

В эту строку вносим ID способности к которой генерируем скрипт. Мы так же можем генерировать скрипт для нескольких способностей, для этого достаточно в строке ***Spells IDs*** записать все IDs необходимых способностей через пробел.

> Данная строка имеет форматирование под ID способностей дополнения ***World of Warctaft: Legion***, то есть от 1 до 6 цифр.

Для демонстрации введу случайные ID:

![](Img/SpellIDs.jpg)

## Заполнение строки "Script Name"

Пишем название класса скрипта:

![](Img/ScriptName.jpg)

## Выбор регистров скрипта

Выбираем необходимые нам регистры:

![](Img/ScriptName.jpg)

Перед добавлением, в строке ***Function Name*** можно установить название метода для этого регистра.
Добавляем регистр кнопкой ![Add Register](Img/AddRegButt.jpg) или с помощью клавиши ***Enter***.

## Удаление регистров

Лишние регистры можно так же удалить. Для этого нужно выбрать не нужный нам регистр и кликнуть на ![](Img/RemoveRegButt.jpg), либо нажать клавиши ***Enter*** или ***Delete***.

![](Img/RemoveReg.jpg)

## Генерация скрипта

После установки нужных нам параметров, нажимаем кнопку ***Generate***.

![](Img/Generate.jpg)

Программа проанализирует нужный `.cpp`
 [файл](https://github.com/Yourp/UWOWDevelopHelper/wiki/Settings#scripts--classes)
 скрипта и создаст в нем класс этого скрипта:
```
/** 111111 222222 333333 444444 555555 */
class spell_pri_TEST_SCRIPT : public AuraScript
{
    PrepareAuraScript(spell_pri_TEST_SCRIPT);

    void OnProc(AuraEffect const* AurEff, ProcEventInfo& EventInfo)
    {

    }

    void OnCalcAmount(AuraEffect const* AuraEff, float& Amount, bool& CanBeRecalculated)
    {

    }

    void HandleAfterDispel(DispelInfo* Info)
    {

    }

    void Register() override
    {
        OnEffectProc += AuraEffectProcFn(spell_pri_TEST_SCRIPT::OnProc, EFFECT_0, SPELL_AURA_DUMMY);
        DoEffectCalcAmount += AuraEffectCalcAmountFn(spell_pri_TEST_SCRIPT::OnCalcAmount, EFFECT_0, SPELL_AURA_SCHOOL_ABSORB);
        AfterDispel += AuraDispelFn(spell_pri_TEST_SCRIPT::HandleAfterDispel);
    }
};
```

Зарегистрирует скрипт в 
[базу данных](https://github.com/Yourp/UWOWDevelopHelper/wiki/Settings#database)
 и автоматически создаст `.sql` 
[файл](https://github.com/Yourp/UWOWDevelopHelper/wiki/Settings#sql--saves)
 с кодом для отправки в репозиторий:
```
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES ('111111', 'spell_pri_TEST_SCRIPT');
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES ('222222', 'spell_pri_TEST_SCRIPT');
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES ('333333', 'spell_pri_TEST_SCRIPT');
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES ('444444', 'spell_pri_TEST_SCRIPT');
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES ('555555', 'spell_pri_TEST_SCRIPT');
```

