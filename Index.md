```c#
@if (Model.CursosComPaginacao.TotalItemCount > 0)
{
    @await Html.PartialAsync("_CardPaginacaoCursoPartial.cshtml", Model.CursosComPaginacao);
}
```

```
<input type="file" class="btn btn-primary" name="arquivo" id="arquivo"/>
```
```
<input type="file" class="btn btn-primary" name="arquivo" id="arquivo" onchange="CarregarImagem(this)" />
```
```
@section Scripts {
    <script>
        function CarregarImagem(input) {
            if (input.files && input.files[0]) {
                var reader = new FileReader();
                reader.onload = function (e) {
                    $("#arquivo" ).show();
                    $("#arquivo").attr('src', e.target.result).width(300).height(300);
                }
            }
            reader.readAsDataURL(input.files[0]);
        }
    </script>
}
```


```c#
@RenderSection("Scripts", required: false)
```
`</body>`
`<div asp-validation-summary="ModelOnly" class="text-danger"></div>`

```html
<div class="form-group">
    <img src="#" name="arquivo" id="arquivo" height="300" width="300" class="border border-secondary rounded" style="display: none;" />
</div>


 <img class="card-img-top" alt="Card image cap" src="@Model.BannerBase64" />
```

`<div class="card">`
```html
 <img class="card-img-top" alt="Card image cap" src="@Model.BannerBase64" />

<h1>Projeto TDS Tecnologia</h1> 
```
```html
@model IEnumerable<TDSTecnologia.Site.Core.Entities.Curso>

@{
    ViewData["Title"] = "Index";
}

<div class="text-center text-secondary">
    <h1>Próximos Cursos</h1>
    <p>Veja aqui nossos proximos cursos agendados, se preferir acesso nosso <b>Calendário completo</b>.</p>
</div>
<div class="row">
    @foreach (var item in Model)
    {
        @await Html.PartialAsync("_CardCursoPartial.cshtml", item)
    }
</div>
```