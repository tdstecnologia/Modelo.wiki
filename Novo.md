```html
<div class="card-footer text-muted" style="padding : 0px; height:50px;">
    <table class="table table-bordered">
        <tr>
            <td>@Model.Turno.Descricao()</td>
            <td>@Model.QuantidadeAula <small>Aulas</small></td>
            <td>@Model.DataInicio.ToString("dd/MM/yyyy")</td>
        </tr>
    </table>
</div>


<div class="card-footer text-muted" style="min-height:50px;">
    <div class="row">
        <div class="col-4 col-sm-4 col-md-4 border-right">@Model.Turno.Descricao()</div>
        <div class="col-4 col-sm-4 col-md-4 border-right">@Model.QuantidadeAula <small>Aulas</small></div>
        <div class="col-4 col-sm-4 col-md-4" style="padding-right:0px;"><small>@Model.DataInicio.ToString("dd/MM/yyyy")</small></div>
    </div>
</div>


<div class="col-sm-6 col-md-4" style="margin-top:10px;">

<div class="col-sm-6 col-md-6 col-lg-4" style="margin-top:10px;">

<div class="col-12 col-lg-8 offset-lg-2">

<div class="col-12">

<input type="file"  class="btn btn-primary form-control" name="arquivo" id="arquivo" onchange="CarregarImagem(this)" />
```

`_context.Update(curso);`
```c#
_context.Update(curso);
_context.Entry<Curso>(curso).Property(c => c.Banner).IsModified = false;
public async Task<IActionResult> Alterar(int id, [Bind("Id,Nome,Descricao,QuantidadeAula,DataInicio,Turno")]

<div class="form-group">
    <label asp-for="Turno" class="control-label"></label>
    <select asp-for="Turno" class="form-control">
        @foreach (DomTurno turno in Enum.GetValues(typeof(DomTurno)))
        {
            if (Model.Turno.Equals(turno))
            {
                <option selected="selected" value="@turno.ToString()">@turno.Descricao()</option>
            }
            else
            {
                <option value="@turno.ToString()">@turno.Descricao()</option>
            }
        }
    </select>
    <span asp-validation-for="Turno" class="text-danger"></span>
</div>
```

```c#
public async Task<IActionResult> Novo([Bind("Id,Nome,Descricao,QuantidadeAula,DataInicio,Turno")]
```

```#html
<div class="form-group">
    <label asp-for="Turno" class="control-label"></label>
    <select asp-for="Turno" class="form-control">
        @foreach (DomTurno turno in Enum.GetValues(typeof(DomTurno)))
        {
            <option value="@turno.ToString()">@turno.Descricao()</option>
        }
    </select>
    <span asp-validation-for="Turno" class="text-danger"></span>
</div>
```
```html
<form asp-action="Novo" enctype="multipart/form-data">

<div class="form-group">
    <label for="arquivo" class="control-label"></label>
    <input type="file" class="btn btn-primary" name="arquivo" id="arquivo" />
</div>
```

```html
@model TDSTecnologia.Site.Core.Entities.Curso

@{
    ViewData["Title"] = "Create";
}

<div>
    <h1 class="text-center">Cadastro de Curso</h1>
</div>
<hr />
<div class="row">
    <div class="col-md-8 offset-2">
        <form asp-action="Novo">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>

            <div class="form-group">
                <label asp-for="Nome" class="control-label"></label>
                <input asp-for="Nome" class="form-control" />
                <span asp-validation-for="Nome" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="Descricao" class="control-label">Descrição</label>
                <textarea asp-for="Descricao" class="form-control" rows="5"></textarea>
                <span asp-validation-for="Descricao" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="QuantidadeAula" class="control-label">Nº de Aulas</label>
                <input asp-for="QuantidadeAula" class="form-control" />
                <span asp-validation-for="QuantidadeAula" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="DataInicio" class="control-label">Data Início</label>
                <input asp-for="DataInicio" class="form-control" type="date" />
                <span asp-validation-for="DataInicio" class="text-danger"></span>
            </div>
            <div class="form-group">
                <input type="submit" value="Salvar" class="btn btn-primary" />
            </div>
        </form>
        <div>
            <a asp-action="Index">Voltar</a>
        </div>
    </div>
</div>

```